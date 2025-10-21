# Google Doc Sync System - Technical Specification

## Executive Summary

This specification outlines a unified content synchronization system that uses the **Claude Agent SDK** as the core orchestration layer to maintain one-directional sync from Google Docs (source of truth) to Figma designs and GitHub repositories.

**Key Goals:**
- Google Doc as single source of truth for all copy/content
- Automated one-way sync: Google Doc → Figma & GitHub
- Claude Agent SDK as intelligent orchestration engine
- Real-time or near-real-time content propagation

**Feasibility: ✅ YES - This is achievable with the Claude Agent SDK**

---

## System Overview

### Architecture Diagram

```
┌─────────────────┐
│  Google Doc     │ ◄── Source of Truth
│  (Content)      │
└────────┬────────┘
         │
         │ Webhooks/Polling
         ▼
┌─────────────────────────────────────┐
│   Claude Agent SDK Core             │
│   ┌───────────────────────────┐    │
│   │  Main Agent               │    │
│   │  - Change Detection       │    │
│   │  - Content Parsing        │    │
│   │  - Routing Logic          │    │
│   └───────┬───────────────────┘    │
│           │                         │
│   ┌───────┴───────────┐            │
│   │                   │            │
│   ▼                   ▼            │
│ ┌─────────┐      ┌─────────┐      │
│ │ Figma   │      │ GitHub  │      │
│ │ Subagent│      │ Subagent│      │
│ └─────────┘      └─────────┘      │
│      │                 │           │
│      │  MCP Servers    │           │
│      ▼                 ▼           │
│ ┌─────────┐      ┌─────────┐      │
│ │ Figma   │      │ GitHub  │      │
│ │ MCP     │      │ MCP     │      │
│ └─────────┘      └─────────┘      │
└──────┬─────────────────┬───────────┘
       │                 │
       ▼                 ▼
┌─────────────┐   ┌─────────────┐
│ Figma API   │   │ GitHub API  │
│ (Plugin)    │   │ (GraphQL)   │
└─────────────┘   └─────────────┘
```

---

## Technical Architecture

### 1. Claude Agent SDK Core Components

#### Main Orchestration Agent
- **Role**: Central coordinator and decision maker
- **Responsibilities**:
  - Listen for Google Doc changes (via webhook endpoint or polling)
  - Parse and structure content from Google Docs
  - Identify target destinations (Figma files, GitHub repos)
  - Delegate sync tasks to specialized subagents
  - Handle errors and retry logic
  - Maintain sync state and audit logs

#### Subagents
- **Figma Subagent**: Specialized agent for Figma updates
- **GitHub Subagent**: Specialized agent for GitHub commits
- **Benefits**: Parallel processing, specialized context, isolated error handling

#### MCP Servers (Model Context Protocol)
Custom MCP servers extend the SDK with external integrations:

1. **Google Docs MCP Server**
   - Authenticate with Google OAuth
   - Watch for document changes
   - Extract document content and structure
   - Parse formatting, headings, lists, etc.

2. **Figma MCP Server**
   - Authenticate with Figma API
   - Load Figma Plugin context
   - Find and update text nodes
   - Handle font loading requirements
   - Map content to specific text layers

3. **GitHub MCP Server**
   - Authenticate with GitHub token
   - Create commits via GraphQL API
   - Update specific files in repo
   - Handle branch management

---

## Component Details

### A. Google Docs Integration

#### Change Detection Methods

**Option 1: Google Drive API Push Notifications (Recommended)**
```javascript
// Webhook setup
POST https://www.googleapis.com/drive/v3/files/{fileId}/watch
{
  "id": "unique-channel-id",
  "type": "web_hook",
  "address": "https://your-agent-endpoint.com/webhook"
}
```

**Option 2: Polling with Revisions API**
```javascript
// Check for new revisions periodically
GET https://docs.googleapis.com/v1/documents/{documentId}
// Compare with last known revision
```

#### Content Extraction
```javascript
// Google Docs API structure
GET https://docs.googleapis.com/v1/documents/{documentId}

// Response includes:
{
  "body": {
    "content": [
      {
        "paragraph": {
          "elements": [
            {
              "textRun": {
                "content": "Your text here",
                "textStyle": {...}
              }
            }
          ]
        }
      }
    ]
  }
}
```

#### Mapping Strategy
Use structured markers in Google Doc to identify sync targets:

```
# Button Copy [figma:button-text] [github:components/Button.tsx]
Click Here

# Hero Title [figma:hero-heading] [github:content/landing.json]
Welcome to Our App
```

### B. Figma Integration

#### Challenge: Read-Only REST API
The Figma REST API only supports GET operations. **Solution: Figma Plugin + Bridge**

#### Architecture
```
Claude Agent → Figma Plugin (runs in Figma) → Figma File Updates
```

#### Implementation Approach

**1. Custom Figma Plugin**
```typescript
// Figma Plugin (runs in Figma desktop/browser)
figma.showUI(__html__, { width: 300, height: 200 });

// Listen for messages from Claude Agent
figma.ui.onmessage = async (msg) => {
  if (msg.type === 'update-text') {
    const { nodeId, newText } = msg;

    // Find node
    const node = figma.getNodeById(nodeId) as TextNode;

    // Load font
    await figma.loadFontAsync(node.fontName as FontName);

    // Update text
    node.characters = newText;

    figma.notify('Text updated!');
  }
};
```

**2. Bridge Service**
```javascript
// HTTP server that communicates with Figma Plugin
// Claude Agent → Bridge → Figma Plugin (via WebSocket/HTTP)

class FigmaBridge {
  async updateText(fileId, nodeId, text) {
    // Send message to Figma Plugin
    await this.sendToPlugin({
      type: 'update-text',
      nodeId: nodeId,
      newText: text
    });
  }
}
```

#### Alternative: Figma File URL Approach
For simpler use cases, maintain a mapping file:
```json
{
  "copy_mappings": {
    "button_cta": {
      "doc_marker": "[button-cta]",
      "figma_file": "file-id-123",
      "figma_node": "node-id-456"
    }
  }
}
```

### C. GitHub Integration

#### Using GitHub GraphQL API (Recommended)

```graphql
mutation CreateCommit($input: CreateCommitOnBranchInput!) {
  createCommitOnBranch(input: $input) {
    commit {
      url
    }
  }
}
```

**Input Structure:**
```javascript
{
  branch: {
    repositoryNameWithOwner: "user/repo",
    branchName: "main"
  },
  message: {
    headline: "Update copy from Google Doc"
  },
  fileChanges: {
    additions: [
      {
        path: "content/copy.json",
        contents: base64Encode(newContent)
      }
    ]
  },
  expectedHeadOid: "current-commit-sha"
}
```

#### File Update Patterns

**Pattern 1: JSON Content File**
```json
// content/copy.json
{
  "hero_title": "Welcome to Our App",
  "hero_subtitle": "The best app ever",
  "cta_button": "Get Started"
}
```

**Pattern 2: Markdown Documentation**
```markdown
// docs/copy.md
# Marketing Copy

## Hero Section
Welcome to Our App
The best app ever

## Call to Action
Get Started
```

**Pattern 3: Code Constants**
```typescript
// src/constants/copy.ts
export const COPY = {
  HERO_TITLE: 'Welcome to Our App',
  HERO_SUBTITLE: 'The best app ever',
  CTA_BUTTON: 'Get Started'
};
```

---

## Data Flow

### Sync Flow Sequence

```
1. Change Detected in Google Doc
   └─> Google Drive webhook fires

2. Claude Agent Receives Webhook
   └─> Main agent activated

3. Content Extraction
   └─> Google Docs MCP fetches latest content
   └─> Parse markers and identify targets

4. Parallel Subagent Dispatch
   ├─> Figma Subagent
   │   └─> Load Figma MCP
   │   └─> Send update to Figma Bridge
   │   └─> Bridge communicates with Plugin
   │   └─> Plugin updates text nodes
   │
   └─> GitHub Subagent
       └─> Load GitHub MCP
       └─> Format content for target files
       └─> Create commit via GraphQL
       └─> Push to repository

5. Status Reporting
   └─> Main agent collects results
   └─> Log sync status
   └─> Send notifications (optional)
```

### Example Sync Operation

**Google Doc Content:**
```
# Landing Page Copy

## Hero Title [sync:hero-title]
Welcome to DocSync

## Hero Description [sync:hero-desc]
Seamlessly sync your content across platforms
```

**Figma Update:**
- Find text node with tag `hero-title`
- Update to "Welcome to DocSync"
- Find text node with tag `hero-desc`
- Update to "Seamlessly sync your content across platforms"

**GitHub Update:**
```json
// content/landing.json (committed to GitHub)
{
  "hero": {
    "title": "Welcome to DocSync",
    "description": "Seamlessly sync your content across platforms"
  },
  "last_synced": "2025-10-21T18:45:00Z",
  "source": "Google Doc ID: 1abc..."
}
```

---

## Implementation with Claude Agent SDK

### Project Structure

```
doc-sync-agent/
├── src/
│   ├── agent.ts                 # Main Claude Agent
│   ├── subagents/
│   │   ├── figma-agent.ts      # Figma sync subagent
│   │   └── github-agent.ts     # GitHub sync subagent
│   ├── mcp-servers/
│   │   ├── google-docs/        # Google Docs MCP server
│   │   ├── figma/              # Figma MCP server
│   │   └── github/             # GitHub MCP server
│   ├── services/
│   │   ├── webhook-server.ts   # Receive Google Doc webhooks
│   │   ├── figma-bridge.ts     # Bridge to Figma Plugin
│   │   └── content-parser.ts   # Parse and map content
│   └── config/
│       └── mappings.json       # Document mapping config
├── figma-plugin/
│   ├── code.ts                 # Figma plugin code
│   └── manifest.json
└── package.json
```

### Core Agent Implementation

```typescript
import { Agent } from '@anthropic-ai/sdk';

class DocSyncAgent extends Agent {
  async handleDocChange(docId: string) {
    // Step 1: Extract content from Google Doc
    const content = await this.mcpServers.googleDocs.getDocument(docId);

    // Step 2: Parse content and identify targets
    const parsed = this.parseContent(content);

    // Step 3: Dispatch to subagents
    const results = await Promise.all([
      this.subagents.figma.sync(parsed.figmaMappings),
      this.subagents.github.sync(parsed.githubMappings)
    ]);

    // Step 4: Report results
    return this.reportStatus(results);
  }

  parseContent(content) {
    // Extract markers like [sync:hero-title]
    // Map to Figma nodes and GitHub file paths
    // Return structured mapping
  }
}
```

### MCP Server Example (Google Docs)

```typescript
// mcp-servers/google-docs/server.ts
import { MCPServer } from '@anthropic-ai/mcp';
import { google } from 'googleapis';

export class GoogleDocsMCPServer extends MCPServer {
  private docs;

  async initialize() {
    const auth = await this.authenticate();
    this.docs = google.docs({ version: 'v1', auth });
  }

  async getDocument(docId: string) {
    const response = await this.docs.documents.get({
      documentId: docId
    });
    return this.extractText(response.data);
  }

  async watchDocument(docId: string, webhookUrl: string) {
    const drive = google.drive({ version: 'v3', auth: this.auth });
    await drive.files.watch({
      fileId: docId,
      requestBody: {
        id: `doc-sync-${docId}`,
        type: 'web_hook',
        address: webhookUrl
      }
    });
  }

  extractText(docData) {
    // Parse Google Docs structure and extract text
    // Return structured content with markers
  }
}
```

### Webhook Server

```typescript
// services/webhook-server.ts
import express from 'express';

const app = express();

app.post('/webhook/google-docs', async (req, res) => {
  const channelId = req.headers['x-goog-channel-id'];
  const resourceState = req.headers['x-goog-resource-state'];

  if (resourceState === 'update') {
    // Extract doc ID from channel
    const docId = extractDocId(channelId);

    // Trigger agent
    await docSyncAgent.handleDocChange(docId);
  }

  res.status(200).send('OK');
});

app.listen(3000);
```

---

## Implementation Phases

### Phase 1: Foundation (Week 1-2)
- [ ] Set up Claude Agent SDK project
- [ ] Implement Google Docs MCP server
- [ ] Create webhook receiver
- [ ] Build content parser with marker extraction
- [ ] Set up basic testing with sample Google Doc

### Phase 2: GitHub Integration (Week 2-3)
- [ ] Implement GitHub MCP server
- [ ] Build GitHub subagent
- [ ] Test one-way sync: Google Doc → GitHub
- [ ] Implement commit message generation
- [ ] Add error handling and retry logic

### Phase 3: Figma Integration (Week 3-5)
- [ ] Build Figma Plugin
- [ ] Implement Figma Bridge service
- [ ] Create Figma MCP server
- [ ] Build Figma subagent
- [ ] Test one-way sync: Google Doc → Figma
- [ ] Handle font loading and text node updates

### Phase 4: Orchestration (Week 5-6)
- [ ] Integrate subagents with main agent
- [ ] Implement parallel sync operations
- [ ] Add conflict resolution logic
- [ ] Build mapping configuration UI
- [ ] Create status dashboard

### Phase 5: Production (Week 6-8)
- [ ] Deploy webhook server
- [ ] Set up monitoring and logging
- [ ] Add authentication and security
- [ ] Implement rate limiting
- [ ] Create user documentation
- [ ] Production testing and deployment

---

## Challenges & Solutions

### Challenge 1: Figma API Limitations
**Problem**: Figma REST API is read-only

**Solutions**:
1. **Figma Plugin Bridge** (Recommended)
   - Build custom plugin that runs in Figma
   - Plugin listens for updates from Claude Agent
   - Communicates via WebSocket or HTTP
   - Plugin has full write access to Figma files

2. **URL-based Manual Trigger**
   - Generate Figma plugin URL with parameters
   - User opens URL to apply updates
   - Less automated but simpler

### Challenge 2: Real-time Sync
**Problem**: Google Drive webhooks may have delays

**Solutions**:
1. Hybrid approach: webhooks + periodic polling
2. Batch updates within time window
3. Manual trigger option via command

### Challenge 3: Content Mapping
**Problem**: Mapping Google Doc sections to Figma nodes and GitHub files

**Solutions**:
1. **Marker-based approach** (Recommended)
   - Use tags like `[sync:identifier]` in Google Doc
   - Maintain mapping config file
   - Agent parses markers and routes content

2. **AI-powered mapping**
   - Use Claude to infer mapping from structure
   - Learn patterns over time
   - Requires more sophisticated logic

### Challenge 4: Authentication
**Problem**: Managing OAuth tokens for multiple services

**Solutions**:
1. Store tokens securely in environment variables
2. Use MCP server authentication patterns
3. Implement token refresh logic
4. Consider using service accounts where possible

### Challenge 5: Figma Text Node Identification
**Problem**: Finding specific text nodes to update

**Solutions**:
1. Use Figma layer names as identifiers
2. Maintain mapping file: `{ "hero-title": "node-id-123" }`
3. Use Figma Plugin to tag nodes with metadata
4. Search by text pattern (less reliable)

---

## Alternative Architectures

### Option A: Serverless Architecture
```
Google Doc → Cloud Function → Pub/Sub → Claude Agent (Cloud Run)
                                       ├─> Figma Worker
                                       └─> GitHub Worker
```

**Pros**: Scalable, cost-effective for low volume
**Cons**: Cold starts, more complex deployment

### Option B: Background Service
```
Long-running Node.js service with Claude Agent SDK
- Polling every N minutes
- Process queue of changes
- Simple deployment
```

**Pros**: Simple, predictable, easy to debug
**Cons**: Not real-time, always running

### Option C: GitHub Actions Based
```
Google Doc → Webhook → GitHub Dispatch → GitHub Action
                                       └─> Claude Agent runs in Action
```

**Pros**: Leverages existing GitHub infrastructure
**Cons**: Limited to GitHub-centric workflows

---

## Technology Stack

### Core
- **Claude Agent SDK** (Python or TypeScript)
- **Node.js** / **TypeScript** (recommended for JS ecosystem)
- **Express** (webhook server)

### APIs & SDKs
- **Google APIs**: `googleapis` npm package
- **Figma Plugin API**: Built-in Figma types
- **GitHub GraphQL API**: `@octokit/graphql` or REST API
- **Anthropic SDK**: Claude Agent SDK

### Infrastructure
- **Hosting**: Cloud Run, AWS Lambda, or traditional VPS
- **Storage**: Redis/PostgreSQL for state management
- **Monitoring**: DataDog, Sentry, or CloudWatch

---

## Configuration Example

```yaml
# config.yaml
google_docs:
  document_id: "1abc123def456"
  watch_interval: 300  # seconds

figma:
  file_id: "xyz789"
  access_token: "${FIGMA_TOKEN}"
  bridge_url: "http://localhost:9001"

github:
  repo: "username/repository"
  branch: "main"
  token: "${GITHUB_TOKEN}"

mappings:
  - doc_marker: "[hero-title]"
    figma_node: "123:456"
    github_file: "content/landing.json"
    github_path: "hero.title"

  - doc_marker: "[cta-button]"
    figma_node: "123:789"
    github_file: "src/constants/copy.ts"
    github_path: "COPY.CTA_BUTTON"
```

---

## Security Considerations

1. **API Token Management**
   - Store in environment variables or secrets manager
   - Rotate tokens regularly
   - Use minimal required scopes

2. **Webhook Validation**
   - Verify Google webhook signatures
   - Use HTTPS only
   - Implement rate limiting

3. **Access Control**
   - Restrict who can trigger syncs
   - Audit log all changes
   - Implement rollback capability

4. **Data Privacy**
   - Don't log sensitive content
   - Encrypt tokens at rest
   - Follow GDPR/privacy requirements

---

## Success Metrics

1. **Sync Latency**: Time from Google Doc edit to Figma/GitHub update
   - Target: < 2 minutes

2. **Sync Accuracy**: % of changes successfully propagated
   - Target: > 99%

3. **Error Rate**: % of sync operations that fail
   - Target: < 1%

4. **Recovery Time**: Time to resolve failed syncs
   - Target: < 5 minutes (automated retry)

---

## Conclusion

**Is this possible?** ✅ **YES**

**Using Claude Agent SDK as the core?** ✅ **HIGHLY RECOMMENDED**

The Claude Agent SDK is an excellent fit for this use case because:

1. **MCP Architecture**: Perfect for integrating multiple external APIs (Google, Figma, GitHub)
2. **Subagents**: Enable parallel processing of Figma and GitHub updates
3. **Built-in Tools**: File operations, error handling, and session management
4. **Intelligent Orchestration**: Claude can make smart decisions about content mapping and conflict resolution
5. **Extensibility**: Easy to add new sync targets (Notion, Slack, etc.)

**Recommended Approach:**
Start with GitHub integration (simpler API), validate the Claude Agent SDK workflow, then add Figma integration with the plugin bridge approach. This gives you a working proof-of-concept quickly while tackling the more complex Figma challenge separately.

**Development Time Estimate**: 6-8 weeks for full implementation
**Complexity**: Medium-High (mostly due to Figma Plugin bridge)
**Maintenance**: Low (once stable, mostly API monitoring)

---

## Next Steps

1. **Proof of Concept** (1 week)
   - Set up Claude Agent SDK
   - Implement Google Docs → GitHub sync only
   - Test with simple content mapping

2. **Evaluate Figma Plugin Approach** (1 week)
   - Build minimal Figma plugin
   - Test bridge communication
   - Validate text node updates

3. **Full Implementation** (4-6 weeks)
   - Follow implementation phases above
   - Iterative testing and refinement

4. **Production Deployment**
   - Choose hosting platform
   - Set up monitoring
   - Deploy and validate
