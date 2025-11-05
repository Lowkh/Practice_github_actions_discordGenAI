
# GitHub Actions + Discord Integration Practical
**Duration:** 2 hours | **Level:** Intermediate

## Learning Objectives

By the end of this practical, students will be able to:
- Create and configure Discord webhooks
- Send messages to Discord from GitHub Actions workflows
- Implement notification workflows for CI/CD events
- Build interactive Discord embeds with workflow information
- Troubleshoot Discord integration issues

## Prerequisites

- Completion of Practicals 1-3
- A Discord server where you have admin/manage webhooks permissions
- Basic understanding of GitHub Actions workflows

---

## Part A: Understanding Discord Webhooks (20 minutes)

### What is a Discord Webhook?

A Discord webhook is a URL that allows external applications (like GitHub Actions) to send messages directly to a Discord channel without needing a bot to be present. It's a simple HTTP POST request mechanism.

**Key Points:**
- Webhooks send messages to specific channels
- Anyone with the webhook URL can post to that channel
- Keep webhook URLs secret (store them in GitHub Secrets)
- Each webhook can be customized with a username and avatar

### How It Works

```
GitHub Actions Workflow
         ↓
    (HTTP POST)
         ↓
Discord Webhook URL
         ↓
Discord Channel
```

---

## Part B: Setting Up Discord Webhooks (25 minutes)

### Exercise 1: Create a Discord Webhook

**Step-by-step:**

1. **Open Discord Server Settings**
   - Go to your Discord server
   - Click on the server name (top-left)
   - Select "Server Settings"

2. **Navigate to Integrations**
   - In the left sidebar, find "Integrations"
   - Click on "Integrations"

3. **Create a New Webhook**
   - Click "New Webhook" button
   - Choose a name (e.g., "GitHub Actions Bot")
   - Select the channel where messages will appear
   - Click "Create Webhook"

4. **Copy the Webhook URL**
   - Click "Copy Webhook URL"
   - The URL looks like: `https://discordapp.com/api/webhooks/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_TOKEN`

5. **Store as GitHub Secret**
   - Go to your GitHub repository
   - Settings → Secrets and variables → Actions
   - Click "New repository secret"
   - Name: `DISCORD_WEBHOOK`
   - Value: Paste the webhook URL
   - Click "Add secret"

### Exercise 2: Verify Setup

Create a test workflow to verify the webhook works:

```yaml
name: Discord Webhook Test

on: workflow_dispatch

jobs:
  test-webhook:
    runs-on: ubuntu-latest
    steps:
      - name: Send test message
        run: |
          curl -X POST ${{ secrets.DISCORD_WEBHOOK }} \
            -H 'Content-Type: application/json' \
            -d '{"content":"✅ Discord webhook is working!"}'
```

**Steps:**
1. Create this file in `.github/workflows/discord-test.yml`
2. Go to Actions tab
3. Click "Discord Webhook Test" workflow
4. Click "Run workflow"
5. Check your Discord channel for the message

---

## Part C: Using Discord Actions from Marketplace (30 minutes)

### Option 1: Simple Message Action

The easiest way is to use pre-built actions from GitHub Marketplace.

#### Using appleboy/discord-action

```yaml
name: CI with Discord Notification

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run tests
        run: npm test
        id: test
      
      - name: Send Discord notification - Success
        if: success()
        uses: appleboy/discord-action@v1.2.0
        with:
          webhook_url: ${{ secrets.DISCORD_WEBHOOK }}
          message: |
            ✅ **Build Successful**
            Repository: ${{ github.repository }}
            Branch: ${{ github.ref_name }}
            Commit: ${{ github.sha }}
            Author: ${{ github.actor }}
      
      - name: Send Discord notification - Failure
        if: failure()
        uses: appleboy/discord-action@v1.2.0
        with:
          webhook_url: ${{ secrets.DISCORD_WEBHOOK }}
          message: |
            ❌ **Build Failed**
            Repository: ${{ github.repository }}
            Branch: ${{ github.ref_name }}
            Author: ${{ github.actor }}
```

**Advantages:**
- Simple and straightforward
- No need for curl commands
- Automatic formatting

#### Using Discord Webhook Action (tsickert/discord-webhook-action)

```yaml
- name: Send Discord message
  uses: tsickert/discord-webhook-action@v1.2.1
  with:
    webhook-url: ${{ secrets.DISCORD_WEBHOOK }}
    content: "Build completed successfully!"
    username: "GitHub Bot"
    avatar-url: "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png"
```

### Exercise 3: Build Status Notifications

Create a workflow that sends different messages based on build status:

```yaml
name: Build Notification

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
        id: lint
      
      - name: Run tests
        run: npm test
        id: test
      
      - name: Build application
        run: npm run build
        id: build
      
      - name: Notify Discord - Build Complete
        if: success()
        uses: tsickert/discord-webhook-action@v1.2.1
        with:
          webhook-url: ${{ secrets.DISCORD_WEBHOOK }}
          username: "GitHub CI"
          avatar-url: "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png"
          content: "✅ Build passed for ${{ github.repository }}"
      
      - name: Notify Discord - Build Failed
        if: failure()
        uses: tsickert/discord-webhook-action@v1.2.1
        with:
          webhook-url: ${{ secrets.DISCORD_WEBHOOK }}
          username: "GitHub CI"
          content: "❌ Build failed for ${{ github.repository }}\nCheck: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
```

---

## Part D: Advanced Discord Embeds (30 minutes)

### Creating Rich Embeds

Discord embeds are formatted messages with colors, fields, thumbnails, and more. You send them as raw JSON data.

#### Exercise 4: Deployment Success Embed

```yaml
name: Deployment Notification with Embed

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy application
        run: echo "Deploying to production..."
      
      - name: Send rich Discord embed
        run: |
          curl -X POST ${{ secrets.DISCORD_WEBHOOK }} \
            -H 'Content-Type: application/json' \
            -d '{
              "username": "Deployment Bot",
              "avatar_url": "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png",
              "embeds": [
                {
                  "title": "🚀 Deployment Successful",
                  "color": 65280,
                  "fields": [
                    {
                      "name": "Repository",
                      "value": "${{ github.repository }}",
                      "inline": true
                    },
                    {
                      "name": "Branch",
                      "value": "${{ github.ref_name }}",
                      "inline": true
                    },
                    {
                      "name": "Commit SHA",
                      "value": "${{ github.sha }}",
                      "inline": false
                    },
                    {
                      "name": "Deployed by",
                      "value": "${{ github.actor }}",
                      "inline": true
                    },
                    {
                      "name": "Environment",
                      "value": "Production",
                      "inline": true
                    },
                    {
                      "name": "View Deployment",
                      "value": "[${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}](Link to workflow)",
                      "inline": false
                    }
                  ],
                  "timestamp": "'$(date -u +'%Y-%m-%dT%H:%M:%SZ')'",
                  "footer": {
                    "text": "GitHub Actions"
                  }
                }
              ]
            }'
```

**Understanding Embed JSON:**
- `title`: Main heading
- `color`: RGB color code (65280 = green, 16711680 = red)
- `fields`: Array of field objects with name and value
- `inline`: Whether field appears inline or full-width
- `timestamp`: When the embed was created
- `footer`: Information at bottom of embed

#### Color Reference
- Success: `65280` (green)
- Failure: `16711680` (red)
- Warning: `16776960` (yellow)
- Info: `3447003` (blue)

### Exercise 5: Test Results Embed

```yaml
name: Test Results Notification

on: push

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: '18'
      
      - run: npm ci
      
      - name: Run tests
        run: npm test -- --reporter=json > test-results.json 2>&1 || true
      
      - name: Send test results to Discord
        run: |
          curl -X POST ${{ secrets.DISCORD_WEBHOOK }} \
            -H 'Content-Type: application/json' \
            -d '{
              "username": "Test Bot",
              "embeds": [
                {
                  "title": "📊 Test Report",
                  "color": 65280,
                  "fields": [
                    {
                      "name": "Total Tests",
                      "value": "42",
                      "inline": true
                    },
                    {
                      "name": "Passed",
                      "value": "40 ✅",
                      "inline": true
                    },
                    {
                      "name": "Failed",
                      "value": "2 ❌",
                      "inline": true
                    },
                    {
                      "name": "Skipped",
                      "value": "0",
                      "inline": true
                    },
                    {
                      "name": "Coverage",
                      "value": "85%",
                      "inline": true
                    },
                    {
                      "name": "Duration",
                      "value": "2.34s",
                      "inline": true
                    }
                  ]
                }
              ]
            }'
```

---

## Part E: Practical Activities (25 minutes)

### Activity 1: Complete CI/CD with Discord Notifications

Create a workflow that:
1. Runs on push to main branch
2. Runs linting, testing, and build steps
3. Sends embeds to Discord for:
   - Build started (info blue)
   - Build passed (success green)
   - Build failed (error red)
4. Includes job details in the embed

**Challenge:** Make the color change based on build status

```yaml
name: Full CI with Discord

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Lint
        run: npm run lint
      
      - name: Test
        run: npm test
      
      - name: Build
        run: npm run build
      
      - name: Success - Notify Discord
        if: success()
        run: |
          curl -X POST ${{ secrets.DISCORD_WEBHOOK }} \
            -H 'Content-Type: application/json' \
            -d '{
              "embeds": [{
                "title": "✅ Build Successful",
                "color": 65280,
                "fields": [
                  {"name": "Repo", "value": "${{ github.repository }}", "inline": true},
                  {"name": "Branch", "value": "${{ github.ref_name }}", "inline": true},
                  {"name": "Commit", "value": "${{ github.sha }}", "inline": false}
                ]
              }]
            }'
      
      - name: Failure - Notify Discord
        if: failure()
        run: |
          curl -X POST ${{ secrets.DISCORD_WEBHOOK }} \
            -H 'Content-Type: application/json' \
            -d '{
              "embeds": [{
                "title": "❌ Build Failed",
                "color": 16711680,
                "fields": [
                  {"name": "Repo", "value": "${{ github.repository }}", "inline": true},
                  {"name": "Branch", "value": "${{ github.ref_name }}", "inline": true},
                  {"name": "View Logs", "value": "${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"}
                ]
              }]
            }'
```

### Activity 2: Deployment Pipeline Notifications

Create a workflow that notifies Discord for:
1. Staging deployment started
2. Staging deployment completed
3. Production deployment approved (manual step)
4. Production deployment completed
5. Rollback notification (if needed)

### Activity 3: PR Review Notifications

Create a workflow that sends to Discord:
1. When a PR is opened - notify team
2. When PR is approved - celebratory message
3. When PR is merged - deployment ready notification
4. Include reviewer information

---

## Part F: Troubleshooting and Best Practices (20 minutes)

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| "Invalid Webhook Token" | Wrong webhook URL | Verify webhook URL in GitHub Secrets |
| Message not appearing | Rate limited | Add delay between requests |
| Embed formatting broken | Invalid JSON | Validate JSON before sending |
| Secret not accessible | Scope issue | Check workflow has access to repo secrets |
| `curl` command fails | Syntax error | Test curl locally first |
| Characters cut off | Embed field limits | Discord limits to 1024 chars per field |

### Debugging Techniques

```yaml
- name: Debug Discord Payload
  run: |
    echo "Webhook URL exists: ${{ secrets.DISCORD_WEBHOOK != '' }}"
    echo "Payload will be sent to Discord"
    # Print sanitized version (hide actual token)
    echo "${{ secrets.DISCORD_WEBHOOK }}" | cut -d'/' -f1-6,7

- name: Test curl locally
  run: |
    # Test basic connectivity
    curl -s -o /dev/null -w "%{http_code}" https://discordapp.com/api/webhooks/test
```

### Best Practices

1. **Keep Webhooks Secret**
   - Always use GitHub Secrets
   - Never commit webhook URLs to code
   - Rotate webhooks periodically

2. **Rate Limiting**
   - Discord allows ~30 messages per minute
   - Add delays if sending multiple messages
   - Group related notifications together

3. **Format for Readability**
   - Use emojis (✅, ❌, ⚠️, 🚀)
   - Include direct links to resources
   - Keep messages concise

4. **Error Handling**
   - Use `if: always()` to notify on any outcome
   - Include error details in failure messages
   - Link to logs for debugging

5. **Content Moderation**
   - Don't spam with every commit
   - Aggregate notifications when possible
   - Consider daily summary for non-critical events

### Example: Production-Grade Notification

```yaml
name: Production Deployment with Discord

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy
        id: deploy
        run: |
          # Deployment logic
          echo "deployment_url=https://example.com" >> $GITHUB_OUTPUT
          echo "deployment_time=$(date -u +'%Y-%m-%d %H:%M:%S UTC')" >> $GITHUB_OUTPUT
      
      - name: Notify deployment complete
        uses: tsickert/discord-webhook-action@v1.2.1
        with:
          webhook-url: ${{ secrets.DISCORD_WEBHOOK }}
          username: "Production Bot"
          content: |
            🚀 **Production Deployment Complete**
            
            **Repository:** ${{ github.repository }}
            **Branch:** ${{ github.ref_name }}
            **Commit:** ${{ github.sha }}
            **Author:** ${{ github.actor }}
            **Time:** ${{ steps.deploy.outputs.deployment_time }}
            
            **[View Live](${{ steps.deploy.outputs.deployment_url }}) | [View Logs](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})**
      
      - name: Notify on failure
        if: failure()
        uses: tsickert/discord-webhook-action@v1.2.1
        with:
          webhook-url: ${{ secrets.DISCORD_WEBHOOK }}
          username: "Alert Bot"
          content: |
            ⚠️ **DEPLOYMENT FAILED**
            
            **Repository:** ${{ github.repository }}
            **Branch:** ${{ github.ref_name }}
            **Commit:** ${{ github.sha }}
            
            **[View Failed Logs](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})**
            
            <@&ROLE_ID_HERE> Attention needed!
```

---

## Integration with Full Suite

This practical should be integrated into the full GitHub Actions suite as **Practical 3.5** (between Practical 3 and 4):

- **After:** Students understand basic jobs and steps
- **Before:** Complex testing workflows
- **Purpose:** Teach notification and communication patterns

Add this to your workflow assignments:
- Have students add Discord notifications to their test workflows
- Require notifications in deployment practicals
- Build a team Discord server for class notifications

---

## Review Questions

1. What is a Discord webhook and how does it differ from a bot?
2. Where should webhook URLs be stored in GitHub?
3. What are the advantages of using embeds over plain text messages?
4. How would you prevent rate limiting when sending multiple Discord messages?
5. What information should be included in a deployment notification?
6. How would you make Discord notifications conditional (only on failure)?
7. What is the maximum character limit for Discord embed fields?

---

## Extension Activities

1. **Interactive Notifications:** Create a Discord message with reaction buttons to trigger workflow re-runs
2. **Custom Bot:** Build a Discord bot using Discord.py that receives webhook messages and responds
3. **Team Dashboard:** Create a dedicated Discord channel that receives all CI/CD notifications
4. **Alert System:** Implement escalation alerts (Slack on warning, Discord on critical)
5. **Approval Workflow:** Use Discord interactions to approve/reject deployments

---

## Summary

Students can now:
- ✓ Create Discord webhooks securely
- ✓ Send notifications from GitHub Actions
- ✓ Format rich embeds with status information
- ✓ Handle different workflow outcomes
- ✓ Debug Discord integration issues
- ✓ Follow security best practices

This practical bridges the gap between automation and team communication, making CI/CD pipelines visible and actionable directly within Discord.
