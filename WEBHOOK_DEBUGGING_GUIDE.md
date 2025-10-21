# Chatwoot Webhook Integration Analysis & Debugging Guide

## Table of Contents
1. [Webhook System Overview](#webhook-system-overview)
2. [Architecture Analysis](#architecture-analysis)
3. [Retry and Fallback Mechanisms](#retry-and-fallback-mechanisms)
4. [Debugging Missing Webhooks](#debugging-missing-webhooks)
5. [Common Issues & Solutions](#common-issues--solutions)
6. [Recommendations](#recommendations)

---

## Webhook System Overview

Chatwoot has a robust webhook system that sends notifications for various events to registered URLs. The system supports multiple webhook types and events.

### Webhook Types
- **Account Webhooks** (`account_type`) - Account-level webhooks
- **Inbox Webhooks** (`inbox_type`) - Inbox-specific webhooks  
- **API Inbox Webhooks** (`api_inbox_webhook`) - Special webhooks for API channels
- **Agent Bot Webhooks** - For agent bot integrations

### Supported Events
The system supports the following webhook events:
- `conversation_status_changed`
- `conversation_updated`
- `conversation_created`
- `contact_created`
- `contact_updated`
- `message_created`
- `message_updated`
- `webwidget_triggered`
- `inbox_created`
- `inbox_updated`

---

## Architecture Analysis

### Event Flow
1. **Event Trigger** → Various listeners (`WebhookListener`, `AgentBotListener`, etc.)
2. **Job Queuing** → `WebhookJob` or `AgentBots::WebhookJob` 
3. **Execution** → `Webhooks::Trigger` class handles the actual HTTP request

### Key Components

#### 1. WebhookListener (`app/listeners/webhook_listener.rb`)
- Listens for events and triggers webhook jobs
- Handles both account-level and API inbox webhooks

#### 2. WebhookJob (`app/jobs/webhook_job.rb`)
- Queued on `:medium` priority queue
- Calls `Webhooks::Trigger.execute()`

#### 3. Webhooks::Trigger (`lib/webhooks/trigger.rb`)
- Makes the actual HTTP POST request
- Uses RestClient with 5-second timeout
- Handles errors and logging

### Database Schema
```sql
create_table "webhooks", force: :cascade do |t|
  t.integer "account_id"
  t.integer "inbox_id"
  t.string "url"
  t.datetime "created_at", null: false
  t.datetime "updated_at", null: false
  t.integer "webhook_type", default: 0
  t.jsonb "subscriptions", default: ["conversation_status_changed", ...]
  t.index ["account_id", "url"], name: "index_webhooks_on_account_id_and_url", unique: true
end
```

---

## Retry and Fallback Mechanisms

### ✅ What EXISTS

#### 1. Sidekiq-Level Retries
- Configured in `config/sidekiq.yml` with `max_retries: 3`
- Provides automatic retry for failed webhook jobs
- Uses exponential backoff by default

#### 2. Error Handling for API Inbox Webhooks
- For `message_created` and `message_updated` events on API inbox webhooks
- Updates message status to `failed` when webhook delivery fails
- Stores error message in `external_error` field

#### 3. Timeout Protection
- 5-second timeout on HTTP requests prevents hanging
- Catches `StandardError` and logs warnings

#### 4. Logging
- Webhook failures are logged: `"Exception: Invalid webhook URL #{@url} : #{e.message}"`
- Various webhook events are logged for debugging

### ❌ What's MISSING

#### 1. No Custom Retry Logic
- No application-level retry mechanism beyond Sidekiq defaults
- No exponential backoff configuration specific to webhooks
- No retry with different endpoints or fallback URLs

#### 2. No Delivery Status Tracking
- No database table to track webhook delivery attempts
- No delivery status dashboard or monitoring
- No webhook delivery analytics

#### 3. No Dead Letter Queue Handling
- No special handling for permanently failed webhooks
- No notification system for failed webhook deliveries

#### 4. No Circuit Breaker Pattern
- No mechanism to temporarily disable webhooks to failing endpoints
- No automatic endpoint health checking

#### 5. Limited Error Handling
- Only updates message status for specific event types (`message_created`, `message_updated`) and only for API inbox webhooks
- Other webhook failures don't update any status

### Current Retry Behavior

Based on the Sidekiq configuration:
- **Max Retries**: 3 attempts
- **Queue**: Medium priority
- **Timeout**: 5 seconds per attempt
- **Retry Schedule**: Sidekiq's default exponential backoff (roughly 15s, 16s, 31s, 96s intervals)

---

## Debugging Missing Webhooks

### Step 1: Verify Webhook Configuration

Run these commands in your Chatwoot Rails console:

```ruby
# Start Rails console
bundle exec rails console

# Check if webhooks are configured for your account
account = Account.find(YOUR_ACCOUNT_ID)  # Replace with your account ID
webhooks = account.webhooks
puts "Total webhooks: #{webhooks.count}"
webhooks.each do |webhook|
  puts "ID: #{webhook.id}, URL: #{webhook.url}, Type: #{webhook.webhook_type}"
  puts "Subscriptions: #{webhook.subscriptions}"
  puts "---"
end

# Check for specific inbox webhooks if using API channels
inbox = Inbox.find(YOUR_INBOX_ID)  # Replace with your inbox ID if applicable
if inbox.channel_type == 'Channel::Api'
  puts "API Inbox webhook URL: #{inbox.channel.webhook_url}"
end
```

### Step 2: Monitor Sidekiq Jobs and Failures

#### Check Sidekiq Web Interface:
```ruby
# Access Sidekiq web UI (usually at /sidekiq in your Chatwoot installation)
# Or check via Rails console:

bundle exec rails console
require 'sidekiq/api'

# Check failed jobs
failed_jobs = Sidekiq::FailedSet.new
puts "Failed jobs count: #{failed_jobs.size}"

# Look for webhook-related failures
failed_jobs.each do |job|
  if job.klass.include?('Webhook')
    puts "Failed Webhook Job: #{job.klass}"
    puts "Error: #{job.error_message}"
    puts "Failed at: #{job.failed_at}"
    puts "Arguments: #{job.args}"
    puts "---"
  end
end

# Check queued webhook jobs
queues = Sidekiq::Queue.new('medium')  # WebhookJob uses medium queue
webhook_jobs = queues.select { |job| job.klass == 'WebhookJob' }
puts "Queued WebhookJobs: #{webhook_jobs.count}"

# Check retry set
retry_set = Sidekiq::RetrySet.new
retry_webhooks = retry_set.select { |job| job.klass.include?('Webhook') }
puts "Retrying webhook jobs: #{retry_webhooks.count}"
```

### Step 3: Enable Detailed Logging

Create a temporary patch to add more logging:

```ruby
# Create a file: config/initializers/webhook_debug.rb
# Add this temporarily for debugging:

if Rails.env.development? || Rails.env.staging?
  module WebhookDebugPatch
    def execute
      Rails.logger.info "🚀 WEBHOOK DEBUG: Attempting to send webhook to #{@url}"
      Rails.logger.info "🚀 WEBHOOK DEBUG: Payload: #{@payload.to_json}"
      Rails.logger.info "🚀 WEBHOOK DEBUG: Webhook type: #{@webhook_type}"
      
      start_time = Time.current
      response = perform_request
      end_time = Time.current
      
      Rails.logger.info "✅ WEBHOOK DEBUG: Successfully sent webhook to #{@url} in #{((end_time - start_time) * 1000).round(2)}ms"
      Rails.logger.info "✅ WEBHOOK DEBUG: Response code: #{response.code}"
      
      response
    rescue StandardError => e
      Rails.logger.error "❌ WEBHOOK DEBUG: Failed to send webhook to #{@url}"
      Rails.logger.error "❌ WEBHOOK DEBUG: Error: #{e.class}: #{e.message}"
      Rails.logger.error "❌ WEBHOOK DEBUG: Backtrace: #{e.backtrace.first(5).join('\n')}"
      
      handle_error(e)
      Rails.logger.warn "Exception: Invalid webhook URL #{@url} : #{e.message}"
    end
  end
  
  Webhooks::Trigger.prepend(WebhookDebugPatch)
end
```

### Step 4: Test Webhook Triggers Manually

```ruby
# In Rails console - manually trigger a webhook
webhook = Webhook.find(YOUR_WEBHOOK_ID)
test_payload = {
  event: 'test_event',
  timestamp: Time.current.iso8601,
  test: true
}

# Queue the job
WebhookJob.perform_later(webhook.url, test_payload)

# Or execute immediately (bypasses queue)
Webhooks::Trigger.execute(webhook.url, test_payload, :account_webhook)
```

### Step 5: Monitor Real-time Events

```ruby
# In Rails console - monitor webhook listener activity
# Create a test conversation/message and watch logs

account = Account.find(YOUR_ACCOUNT_ID)
inbox = account.inboxes.first
contact = inbox.contacts.first || Contact.create!(account: account, name: 'Test Contact')

# Create a conversation
conversation = Conversation.create!(
  account: account,
  inbox: inbox,
  contact: contact,
  status: 'open'
)

# Create a message (this should trigger webhook)
message = Message.create!(
  account: account,
  inbox: inbox,
  conversation: conversation,
  content: 'Test webhook message',
  message_type: 'incoming'
)

# Check if webhook jobs were queued
puts "Checking for queued webhook jobs..."
sleep 2
queues = Sidekiq::Queue.new('medium')
recent_jobs = queues.select { |job| 
  job.klass == 'WebhookJob' && 
  job.created_at > 30.seconds.ago 
}
puts "Recent webhook jobs: #{recent_jobs.count}"
```

### Step 6: Check Application Logs

```bash
# Follow logs in real-time
tail -f log/production.log | grep -i webhook

# Or search for specific patterns
grep -i "webhook\|WebhookJob" log/production.log | tail -20

# Check for specific error patterns
grep -i "Exception: Invalid webhook URL\|webhook.*fail\|RestClient" log/production.log
```

### Step 7: Network-Level Debugging

```bash
# Test from Chatwoot server
curl -X POST \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"test": "webhook", "timestamp": "'$(date -Iseconds)'"}' \
  --max-time 5 \
  -v \
  YOUR_WEBHOOK_URL

# Check DNS resolution
nslookup your-webhook-domain.com

# Check if firewall/network allows outbound connections
telnet your-webhook-domain.com 443  # or 80 for HTTP
```

### Step 8: Webhook Endpoint Debugging

```bash
# Monitor incoming requests on your webhook server
tail -f /var/log/nginx/access.log | grep POST

# Check for any 4xx/5xx responses you might be sending
tail -f /var/log/nginx/access.log | grep -E "40[0-9]|50[0-9]"
```

### Step 9: Comprehensive Diagnostic Script

```ruby
def diagnose_webhooks(account_id, webhook_url = nil)
  puts "🔍 WEBHOOK DIAGNOSTIC REPORT"
  puts "=" * 50
  
  account = Account.find(account_id)
  
  # 1. Check webhook configuration
  puts "\n📋 WEBHOOK CONFIGURATION:"
  webhooks = account.webhooks
  puts "Total webhooks: #{webhooks.count}"
  
  if webhooks.any?
    webhooks.each_with_index do |webhook, index|
      puts "#{index + 1}. URL: #{webhook.url}"
      puts "   Type: #{webhook.webhook_type}"
      puts "   Events: #{webhook.subscriptions.join(', ')}"
      
      # Test connectivity if URL provided
      if webhook_url && webhook.url == webhook_url
        puts "   🧪 Testing connectivity..."
        begin
          response = RestClient::Request.execute(
            method: :post,
            url: webhook.url,
            payload: {test: true, timestamp: Time.current}.to_json,
            headers: { content_type: :json, accept: :json },
            timeout: 5
          )
          puts "   ✅ Connection successful (#{response.code})"
        rescue => e
          puts "   ❌ Connection failed: #{e.message}"
        end
      end
    end
  else
    puts "❌ No webhooks configured!"
  end
  
  # 2. Check Sidekiq status
  puts "\n⚙️  SIDEKIQ STATUS:"
  require 'sidekiq/api'
  
  stats = Sidekiq::Stats.new
  puts "Processed: #{stats.processed}"
  puts "Failed: #{stats.failed}"
  puts "Retry size: #{stats.retry_size}"
  
  # Check medium queue
  medium_queue = Sidekiq::Queue.new('medium')
  webhook_jobs = medium_queue.select { |job| job.klass == 'WebhookJob' }
  puts "Queued WebhookJobs: #{webhook_jobs.count}"
  
  # Check failed webhook jobs
  failed = Sidekiq::FailedSet.new
  failed_webhooks = failed.select { |job| job.klass.include?('Webhook') }
  puts "Failed webhook jobs: #{failed_webhooks.count}"
  
  if failed_webhooks.any?
    puts "\n❌ RECENT WEBHOOK FAILURES:"
    failed_webhooks.first(5).each do |job|
      puts "- #{job.error_message} (#{job.failed_at})"
    end
  end
  
  # 3. Test webhook trigger
  puts "\n🧪 TESTING WEBHOOK TRIGGER:"
  if webhooks.any?
    test_webhook = webhooks.first
    puts "Testing with webhook: #{test_webhook.url}"
    
    begin
      WebhookJob.perform_later(
        test_webhook.url,
        {
          event: 'diagnostic_test',
          timestamp: Time.current.iso8601,
          account_id: account_id
        }
      )
      puts "✅ Webhook job queued successfully"
    rescue => e
      puts "❌ Failed to queue webhook job: #{e.message}"
    end
  end
  
  puts "\n" + "=" * 50
  puts "🏁 DIAGNOSTIC COMPLETE"
end

# Usage:
# diagnose_webhooks(1, "https://your-webhook-url.com/webhook")
```

---

## Common Issues & Solutions

### 1. Webhook URL Issues
- **Problem**: URL is not accessible from Chatwoot server
- **Solution**: Verify network connectivity, DNS resolution, and SSL certificates

### 2. Response Issues
- **Problem**: Webhook endpoint returns 4xx/5xx status codes
- **Solution**: Check your webhook server logs and ensure it returns 2xx responses

### 3. Timeout Issues
- **Problem**: Webhook endpoint takes longer than 5 seconds to respond
- **Solution**: Optimize your webhook handler or increase timeout (requires code change)

### 4. Event Subscription Issues
- **Problem**: Webhook not subscribed to expected events
- **Solution**: Verify webhook subscriptions match the events you want to receive

### 5. Sidekiq Issues
- **Problem**: Sidekiq workers not processing jobs
- **Solution**: Check Sidekiq status, restart workers, verify queue configuration

### 6. SSL Certificate Issues
- **Problem**: Invalid or expired SSL certificates
- **Solution**: Update SSL certificates or use HTTP for testing

---

## Immediate Action Plan

1. **Run the diagnostic script** with your account ID
2. **Check Sidekiq web interface** for failed jobs
3. **Enable debug logging** temporarily
4. **Test manual webhook trigger** to isolate the issue
5. **Monitor logs** while creating test events
6. **Verify network connectivity** from Chatwoot to your endpoint

---

## Recommendations for Improvement

### Short-term Fixes
1. **Enhanced Logging**: Add more detailed webhook delivery logging
2. **Monitoring Dashboard**: Create UI to monitor webhook delivery status
3. **Manual Retry**: Add ability to manually retry failed webhooks

### Long-term Improvements
1. **Enhanced Retry Logic**: Implement webhook-specific retry configuration with longer intervals
2. **Delivery Tracking**: Add database table to track webhook delivery attempts and status
3. **Fallback URLs**: Support multiple webhook URLs per subscription
4. **Circuit Breaker**: Implement temporary disabling of failing endpoints
5. **Dead Letter Queue**: Implement special handling for permanently failed webhooks
6. **Webhook Signatures**: Add HMAC signatures for security
7. **Webhook Testing UI**: Add webhook testing interface in admin panel

---

## Conclusion

The current Chatwoot webhook system provides basic reliability through Sidekiq's retry mechanism but lacks advanced features like delivery tracking, circuit breakers, and comprehensive fallback strategies. The debugging approach outlined above should help identify where webhook delivery failures are occurring and provide actionable steps to resolve them.

For production environments handling high webhook volumes, consider implementing the recommended improvements to ensure robust webhook delivery and monitoring capabilities.