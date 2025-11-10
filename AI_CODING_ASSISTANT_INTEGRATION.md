# AI Coding Assistant Integration Guide
## Bundling AI Features with OpenRouter Support for Jupyter IDE

**Research Date:** 2025-11-10
**Branch:** claude/vscode-standalone-research-011CUzNikWeh6rqXHyBJ565P

---

## Executive Summary

This document outlines how to integrate AI coding assistants that support custom API keys (particularly OpenRouter) into the standalone Jupyter IDE built from VSCode. Multiple open-source and commercial options exist that allow users to bring their own API keys and use various LLM providers.

### Key Findings:
- ✅ **GitHub Copilot** now supports BYOK (Bring Your Own Key) with OpenRouter
- ✅ **Continue.dev** - Most popular open-source option (29.8k stars)
- ✅ **Cline** - Most installed autonomous agent (1.9M installs)
- ✅ **Jupyter AI** - Native Jupyter notebook AI integration
- ✅ All options support OpenRouter for accessing multiple models with single API key

---

## Table of Contents
1. [AI Coding Assistant Options](#ai-coding-assistant-options)
2. [OpenRouter Integration](#openrouter-integration)
3. [Recommended Extensions for Bundling](#recommended-extensions-for-bundling)
4. [Configuration Examples](#configuration-examples)
5. [Pre-configuration Strategy](#pre-configuration-strategy)
6. [Extension Comparison Matrix](#extension-comparison-matrix)
7. [Implementation Guide](#implementation-guide)
8. [User Experience Design](#user-experience-design)

---

## 1. AI Coding Assistant Options

### Option 1: GitHub Copilot with BYOK (Bring Your Own Key)

**Status:** Official GitHub feature (March 2025, VSCode v1.99.0+)

**Key Features:**
- Official GitHub Copilot extension with custom API key support
- Supports multiple providers: OpenRouter, Anthropic, Azure, OpenAI, Gemini, Ollama
- Same interface as standard Copilot
- Code completion, chat, and code generation
- Enterprise-grade quality

**Extension ID:** `GitHub.copilot`

**Supported Providers:**
```
- OpenRouter (multiple models via single API)
- Anthropic Claude (direct API)
- OpenAI (direct API)
- Google Gemini (direct API)
- Azure OpenAI (enterprise)
- Ollama (local models)
```

**Pros:**
- ✅ Official Microsoft/GitHub support
- ✅ Best-in-class AI coding assistance
- ✅ Familiar interface for Copilot users
- ✅ Regular updates and improvements
- ✅ Supports OpenRouter out of the box

**Cons:**
- ❌ Requires GitHub account
- ❌ Some features may require GitHub Copilot license
- ❌ Less transparent than open-source alternatives

**Configuration:**
```json
{
  "github.copilot.advanced": {
    "apiKey": "${OPENROUTER_API_KEY}",
    "apiProvider": "openrouter",
    "model": "anthropic/claude-3.5-sonnet"
  }
}
```

---

### Option 2: Continue.dev (Recommended for Open Source)

**Status:** Open Source (Apache 2.0), 29.8k GitHub stars

**Key Features:**
- Most popular open-source AI coding assistant
- IDE agents, CLI agents, and background agents
- Inline code completion (autocomplete)
- Chat interface with context awareness
- Code editing and generation
- Documentation generation
- Test generation
- Supports 40+ LLM providers including OpenRouter

**Extension ID:** `Continue.continue`

**Repository:** https://github.com/continuedev/continue

**Supported Providers:**
```
- OpenRouter (unified access to 100+ models)
- Anthropic Claude
- OpenAI GPT-4/GPT-3.5
- Google Gemini
- Mistral AI
- Cohere
- Ollama (local)
- LM Studio (local)
- Together AI
- Custom OpenAI-compatible endpoints
- And 30+ more providers
```

**Pros:**
- ✅ Fully open source and transparent
- ✅ Extremely flexible configuration
- ✅ Active development (422+ contributors)
- ✅ Supports most LLM providers
- ✅ No account required
- ✅ Local model support
- ✅ Free to use

**Cons:**
- ❌ Requires manual configuration
- ❌ Less polished than commercial options
- ❌ Documentation can be technical

**Configuration Location:**
```
~/.continue/config.json
```

**Example Configuration:**
```json
{
  "models": [
    {
      "title": "Claude 3.5 Sonnet",
      "provider": "openrouter",
      "model": "anthropic/claude-3.5-sonnet",
      "apiKey": "${OPENROUTER_API_KEY}",
      "apiBase": "https://openrouter.ai/api/v1"
    },
    {
      "title": "DeepSeek Coder (Free)",
      "provider": "openrouter",
      "model": "deepseek/deepseek-coder:free",
      "apiKey": "${OPENROUTER_API_KEY}"
    }
  ],
  "tabAutocompleteModel": {
    "title": "DeepSeek Coder",
    "provider": "openrouter",
    "model": "deepseek/deepseek-coder:free",
    "apiKey": "${OPENROUTER_API_KEY}"
  }
}
```

---

### Option 3: Cline (Claude Dev)

**Status:** Popular VSCode extension, 1.9M+ installs

**Key Features:**
- Autonomous coding agent
- Can create and edit files
- Execute terminal commands
- Browse documentation
- Chat-based interface
- Step-by-step approval mode
- Supports OpenRouter and major providers

**Extension ID:** `saoudrizwan.claude-dev`

**Marketplace:** https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev

**Supported Providers:**
```
- OpenRouter
- Anthropic Claude (direct)
- OpenAI
- Google Gemini
- AWS Bedrock
- Azure OpenAI
- Ollama (local)
- Custom OpenAI-compatible
```

**Pros:**
- ✅ Most installed autonomous agent
- ✅ Very powerful agentic capabilities
- ✅ Great for complex tasks
- ✅ Supports OpenRouter natively
- ✅ Active development

**Cons:**
- ❌ Can be overwhelming for beginners
- ❌ Requires careful monitoring
- ❌ More suited for experienced developers

**Configuration:**
```json
{
  "cline.apiProvider": "openrouter",
  "cline.openRouterApiKey": "${OPENROUTER_API_KEY}",
  "cline.openRouterModelId": "anthropic/claude-3.5-sonnet"
}
```

---

### Option 4: Roo Code

**Status:** Free VSCode extension, growing popularity

**Key Features:**
- Specialized modes: Architect, Code, Debug
- Real-time AI assistance
- OpenRouter integration
- Multiple model support
- Free to use

**Extension ID:** `RooVeterinaryInc.roo-cline`

**Specialized Modes:**
- **Architect Mode:** Planning and design
- **Code Mode:** Writing implementation
- **Debug Mode:** Problem diagnosis

**Supported Providers:**
```
- OpenRouter (primary)
- OpenAI
- Anthropic
- Custom endpoints
```

**Pros:**
- ✅ Specialized modes for different tasks
- ✅ Good OpenRouter integration
- ✅ Free to use
- ✅ User-friendly interface

**Cons:**
- ❌ Newer, less proven
- ❌ Smaller community
- ❌ Limited documentation

---

### Option 5: Jupyter AI (For Jupyter Notebooks)

**Status:** Official Jupyter extension

**Key Features:**
- Native Jupyter notebook integration
- `%%ai` magic command
- Chat interface in JupyterLab
- Support for 10+ providers
- Local model support (Ollama, GPT4All)

**Package:** `jupyter-ai`

**Installation:**
```bash
pip install jupyter-ai[all]
```

**Supported Providers:**
```
- AI21
- Anthropic Claude
- AWS Bedrock
- Cohere
- Google Gemini
- Hugging Face
- MistralAI
- NVIDIA
- OpenAI
- GPT4All (local)
- Ollama (local)
- Custom providers via extensions
```

**Usage in Notebook:**
```python
%load_ext jupyter_ai_magics

%%ai anthropic:claude-3-5-sonnet
Write a function to calculate fibonacci numbers
```

**Pros:**
- ✅ Official Jupyter project
- ✅ Native notebook integration
- ✅ Magic commands for easy use
- ✅ Works in any IPython kernel
- ✅ Supports many providers

**Cons:**
- ❌ Requires JupyterLab/Notebook environment
- ❌ OpenRouter not directly supported (need custom provider)
- ❌ Separate from VSCode AI features

**OpenRouter Integration:**
Can be added via custom provider or by using OpenAI-compatible configuration:

```python
# Set environment variables
import os
os.environ['OPENAI_API_KEY'] = 'your-openrouter-key'
os.environ['OPENAI_API_BASE'] = 'https://openrouter.ai/api/v1'

%%ai openai:anthropic/claude-3.5-sonnet
Your prompt here
```

---

### Option 6: Notebook Intelligence (NBI)

**Status:** AI coding assistant specifically for JupyterLab

**Key Features:**
- Auto-completion in notebooks
- Chat interface
- GitHub Copilot integration
- OpenRouter support via OpenAI-compatible provider
- LiteLLM compatible
- Ollama support for local models

**Package:** `notebook-intelligence`

**Installation:**
```bash
pip install notebook-intelligence
```

**Supported Providers:**
```
- GitHub Copilot (default)
- OpenAI
- OpenRouter (via OpenAI-compatible)
- LiteLLM compatible providers
- Ollama (local)
- Custom providers via extension API
```

**Configuration for OpenRouter:**
```json
{
  "NotebookIntelligence": {
    "provider": "openai-compatible",
    "apiKey": "${OPENROUTER_API_KEY}",
    "apiBase": "https://openrouter.ai/api/v1",
    "model": "anthropic/claude-3.5-sonnet",
    "enableAutoComplete": true,
    "enableChat": true
  }
}
```

**Pros:**
- ✅ Designed specifically for Jupyter notebooks
- ✅ Supports OpenRouter
- ✅ Both autocomplete and chat
- ✅ Extensible architecture
- ✅ Can use GitHub Copilot or custom providers

**Cons:**
- ❌ JupyterLab-specific (not for .py files in VSCode)
- ❌ Newer project, less mature
- ❌ Requires additional setup

---

## 2. OpenRouter Integration

### What is OpenRouter?

**OpenRouter** is a unified API gateway that provides access to 100+ AI models from various providers through a single API key and consistent interface.

**Website:** https://openrouter.ai

### Key Benefits:

1. **Single API Key:** Access multiple models without managing multiple accounts
2. **Cost Optimization:** Compare prices and choose best model for each task
3. **Free Models:** Many models available with `:free` suffix (e.g., `deepseek/deepseek-coder:free`)
4. **Fallback Support:** Automatic fallback if primary model unavailable
5. **Usage Tracking:** Built-in analytics and cost tracking
6. **No Vendor Lock-in:** Easy to switch between models

### Available Models (Examples):

**Free Models:**
```
- deepseek/deepseek-coder:free
- deepseek/deepseek-chat:free
- meta-llama/llama-3-8b-instruct:free
- mistralai/mistral-7b-instruct:free
- google/gemma-7b-it:free
```

**Premium Models:**
```
- anthropic/claude-3.5-sonnet
- anthropic/claude-3-opus
- openai/gpt-4-turbo
- openai/gpt-4o
- google/gemini-pro-1.5
- mistralai/mistral-large
```

### Getting Started with OpenRouter:

1. **Create Account:** Visit https://openrouter.ai
2. **Generate API Key:** Go to Keys page after login
3. **Add Credits (Optional):** For premium models
4. **Use in Extensions:** Configure with your API key

### Pricing:

- **Free Models:** $0.00 per million tokens
- **Premium Models:** Varies by model ($0.15 - $15 per million tokens)
- **No Subscription:** Pay-as-you-go only
- **Credits:** Add as needed, never expire

---

## 3. Recommended Extensions for Bundling

### Tier 1: Essential (Include in Base Build)

#### 1. Continue.dev
**Rationale:**
- Open source and transparent
- Most flexible configuration
- Works for both VSCode and Jupyter scenarios
- No account required
- Free to use

**Bundle Strategy:** Pre-install with default OpenRouter configuration template

#### 2. Jupyter AI
**Rationale:**
- Official Jupyter extension
- Native notebook magic commands
- Essential for notebook-first experience
- Supports many providers

**Bundle Strategy:** Include in Python environment dependencies

### Tier 2: Optional (Recommend for Installation)

#### 3. GitHub Copilot
**Rationale:**
- Best-in-class AI assistance
- BYOK feature supports OpenRouter
- Familiar to many developers

**Bundle Strategy:** List in recommended extensions

#### 4. Cline
**Rationale:**
- Powerful autonomous capabilities
- Great for complex refactoring
- Very popular

**Bundle Strategy:** List in recommended extensions

---

## 4. Configuration Examples

### Pre-configured Continue.dev Setup

Create default config template at `resources/continue-config-template.json`:

```json
{
  "models": [
    {
      "title": "Claude 3.5 Sonnet (OpenRouter)",
      "provider": "openrouter",
      "model": "anthropic/claude-3.5-sonnet",
      "apiKey": "",
      "apiBase": "https://openrouter.ai/api/v1"
    },
    {
      "title": "GPT-4 Turbo (OpenRouter)",
      "provider": "openrouter",
      "model": "openai/gpt-4-turbo",
      "apiKey": "",
      "apiBase": "https://openrouter.ai/api/v1"
    },
    {
      "title": "DeepSeek Coder - FREE",
      "provider": "openrouter",
      "model": "deepseek/deepseek-coder:free",
      "apiKey": "",
      "apiBase": "https://openrouter.ai/api/v1"
    },
    {
      "title": "Llama 3 8B - FREE",
      "provider": "openrouter",
      "model": "meta-llama/llama-3-8b-instruct:free",
      "apiKey": "",
      "apiBase": "https://openrouter.ai/api/v1"
    }
  ],
  "tabAutocompleteModel": {
    "title": "DeepSeek Coder - FREE",
    "provider": "openrouter",
    "model": "deepseek/deepseek-coder:free",
    "apiKey": ""
  },
  "embeddingsProvider": {
    "provider": "openrouter",
    "model": "openai/text-embedding-3-small",
    "apiKey": ""
  }
}
```

### Default VSCode Settings for AI Extensions

Add to `default-settings.json`:

```json
{
  // Continue.dev Settings
  "continue.telemetryEnabled": false,
  "continue.enableTabAutocomplete": true,

  // GitHub Copilot BYOK Settings (if installed)
  "github.copilot.advanced": {
    "debug.overrideEngine": "openrouter",
    "debug.overrideProxyUrl": "https://openrouter.ai/api/v1"
  },

  // Cline Settings (if installed)
  "cline.autoApprove": false,
  "cline.apiProvider": "openrouter",

  // General AI Settings
  "editor.inlineSuggest.enabled": true,
  "editor.suggest.preview": true
}
```

### Environment Variables Template

Create `.env.template`:

```bash
# OpenRouter API Configuration
# Get your API key from: https://openrouter.ai/keys
OPENROUTER_API_KEY=your-openrouter-api-key-here

# Alternative: Direct provider keys
# ANTHROPIC_API_KEY=your-anthropic-key
# OPENAI_API_KEY=your-openai-key
# GEMINI_API_KEY=your-gemini-key
```

---

## 5. Pre-configuration Strategy

### Approach 1: Template-Based Configuration

**Strategy:** Ship with configuration templates, prompt user on first launch

**Implementation:**

1. **Bundle Templates:**
```
resources/
├── config-templates/
│   ├── continue-config.json
│   ├── cline-config.json
│   └── jupyter-ai-config.py
└── .env.template
```

2. **First Launch Wizard:**
```javascript
// On first launch, check if API keys configured
if (!hasConfiguredAPIKeys()) {
    showWelcomeWizard({
        title: "Configure AI Coding Assistant",
        steps: [
            {
                type: "info",
                message: "This IDE supports AI coding assistance via OpenRouter"
            },
            {
                type: "choice",
                message: "Do you have an OpenRouter API key?",
                choices: [
                    "Yes, I have an API key",
                    "No, take me to OpenRouter to create one",
                    "Skip for now"
                ]
            },
            {
                type: "input",
                message: "Paste your OpenRouter API key:",
                secure: true,
                validate: validateAPIKey
            },
            {
                type: "choice",
                message: "Select default model:",
                choices: [
                    "DeepSeek Coder (Free)",
                    "Claude 3.5 Sonnet (Premium)",
                    "GPT-4 Turbo (Premium)",
                    "Custom"
                ]
            }
        ]
    });
}
```

3. **Save Configuration:**
```javascript
function saveAIConfiguration(apiKey, model) {
    // Save to Continue config
    const continueConfig = loadTemplate('continue-config.json');
    continueConfig.models.forEach(m => m.apiKey = apiKey);
    continueConfig.tabAutocompleteModel.apiKey = apiKey;
    saveContinueConfig(continueConfig);

    // Save to environment
    saveEnvVar('OPENROUTER_API_KEY', apiKey);

    // Update VSCode settings
    updateSettings({
        'continue.defaultModel': model
    });
}
```

### Approach 2: Environment Variable Based

**Strategy:** Read from environment variables, documentation-driven setup

**Implementation:**

1. **Check Environment Variables:**
```javascript
const apiKey = process.env.OPENROUTER_API_KEY
    || process.env.ANTHROPIC_API_KEY
    || process.env.OPENAI_API_KEY;

if (!apiKey) {
    showNotification({
        message: "Set up AI coding assistant",
        actions: ["Configure Now", "Learn More", "Dismiss"]
    });
}
```

2. **Documentation:**
Include `AI_SETUP.md` with clear instructions:

```markdown
# Setting Up AI Coding Assistant

## Quick Start

1. Get API key from https://openrouter.ai/keys
2. Set environment variable:
   ```bash
   export OPENROUTER_API_KEY="your-key-here"
   ```
3. Restart Jupyter IDE
4. Start coding with AI assistance!

## Free Models Available

You can use free models without adding credits:
- DeepSeek Coder (best for code)
- Llama 3 8B (general purpose)
- Mistral 7B (lightweight)

## Premium Models

For better results, use premium models:
- Claude 3.5 Sonnet ($3/million tokens)
- GPT-4 Turbo ($10/million tokens)
```

### Approach 3: Hybrid (Recommended)

**Strategy:** Templates + wizard + environment variables

**Implementation:**

1. **Bundle pre-configured templates**
2. **On first launch, show optional setup wizard**
3. **Check environment variables as fallback**
4. **Allow later configuration via settings UI**
5. **Provide comprehensive documentation**

**Benefits:**
- ✅ Works out-of-box with user's existing env vars
- ✅ Friendly wizard for new users
- ✅ Doesn't force configuration
- ✅ Easy to reconfigure later

---

## 6. Extension Comparison Matrix

| Feature | Continue.dev | Cline | GitHub Copilot | Jupyter AI | Notebook Intelligence |
|---------|-------------|-------|----------------|------------|----------------------|
| **License** | Open Source | Proprietary | Proprietary | Open Source | Open Source |
| **OpenRouter Support** | ✅ Native | ✅ Native | ✅ BYOK | ⚠️ Via Custom | ✅ Via OpenAI-compat |
| **Autocomplete** | ✅ Yes | ⚠️ Limited | ✅ Yes | ❌ No | ✅ In Notebooks |
| **Chat Interface** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **Code Editing** | ✅ Yes | ✅ Advanced | ✅ Yes | ⚠️ Basic | ✅ Yes |
| **Autonomous Agents** | ✅ Yes | ✅ Yes | ❌ No | ❌ No | ❌ No |
| **Jupyter Integration** | ✅ Via VSCode | ✅ Via VSCode | ✅ Via VSCode | ✅ Native | ✅ Native |
| **Free to Use** | ✅ Yes | ✅ Yes | ❌ Requires License | ✅ Yes | ✅ Yes |
| **Local Models** | ✅ Ollama | ✅ Ollama | ✅ Ollama | ✅ Ollama/GPT4All | ✅ Ollama |
| **No Account Required** | ✅ Yes | ✅ Yes | ❌ GitHub Account | ✅ Yes | ✅ Yes |
| **Configuration Complexity** | ⚠️ Medium | ⚠️ Medium | ✅ Easy | ✅ Easy | ⚠️ Medium |
| **Active Development** | ✅ Very Active | ✅ Active | ✅ Active | ✅ Active | ⚠️ Moderate |
| **Community Size** | ✅ Large (29.8k★) | ✅ Large (1.9M installs) | ✅ Huge | ✅ Medium | ⚠️ Small |

### Recommendation Summary:

**For All Users (Bundle):**
- ✅ **Continue.dev** - Best balance of features, flexibility, and open source

**For Notebook Users (Bundle):**
- ✅ **Jupyter AI** - Native magic commands and notebook integration

**For Power Users (Recommend):**
- ⭐ **Cline** - Advanced autonomous capabilities
- ⭐ **GitHub Copilot** - If users have existing licenses

---

## 7. Implementation Guide

### Phase 1: Bundle Continue.dev

#### Step 1: Download Extension

```bash
# Download from Open VSX
wget https://open-vsx.org/api/Continue/continue/latest/file -O continue.vsix

# Or from VSCode Marketplace (requires special handling)
```

#### Step 2: Include in Build

```bash
# Add to bundled extensions
mkdir -p vscode/resources/app/extensions
cp continue.vsix vscode/resources/app/extensions/
```

#### Step 3: Pre-configure

```bash
# Create default config
mkdir -p vscode/resources/app/continue-config
cp continue-config-template.json vscode/resources/app/continue-config/
```

#### Step 4: Add to product.json

```json
{
  "extensionRecommendations": [
    "Continue.continue",
    "ms-toolsai.jupyter",
    "ms-python.python"
  ],
  "defaultExtensions": [
    "Continue.continue"
  ]
}
```

### Phase 2: Bundle Jupyter AI

#### Step 1: Add to Python Environment

```bash
# Add to requirements.txt or conda environment
echo "jupyter-ai[all]>=2.0.0" >> requirements.txt
```

#### Step 2: Create Setup Script

```python
# setup_jupyter_ai.py
import os
import json

def configure_jupyter_ai():
    """Configure Jupyter AI with OpenRouter support"""

    # Check for API key
    api_key = os.environ.get('OPENROUTER_API_KEY', '')

    if not api_key:
        print("⚠️  OpenRouter API key not found")
        print("Set OPENROUTER_API_KEY environment variable or configure later")
        return

    # Create config
    config = {
        'AiProvider': {
            'providers': [
                {
                    'name': 'openai',  # Using OpenAI-compatible
                    'api_base': 'https://openrouter.ai/api/v1',
                    'api_key': api_key,
                    'models': [
                        'anthropic/claude-3.5-sonnet',
                        'openai/gpt-4-turbo',
                        'deepseek/deepseek-coder:free'
                    ]
                }
            ]
        }
    }

    # Save config
    config_dir = os.path.expanduser('~/.jupyter')
    os.makedirs(config_dir, exist_ok=True)

    with open(os.path.join(config_dir, 'jupyter_ai_config.json'), 'w') as f:
        json.dump(config, f, indent=2)

    print("✅ Jupyter AI configured with OpenRouter")

if __name__ == '__main__':
    configure_jupyter_ai()
```

#### Step 3: Run on First Launch

```javascript
// In main.js or initialization code
const { spawn } = require('child_process');

function setupJupyterAI() {
    return new Promise((resolve, reject) => {
        const setup = spawn('python', [
            'resources/app/setup_jupyter_ai.py'
        ]);

        setup.on('close', (code) => {
            if (code === 0) resolve();
            else reject(new Error('Setup failed'));
        });
    });
}
```

### Phase 3: Create Setup Wizard

#### Step 1: Create Welcome Extension

```typescript
// extensions/jupyter-ide-welcome/src/extension.ts
import * as vscode from 'vscode';

export function activate(context: vscode.ExtensionContext) {
    // Check if first launch
    const hasConfigured = context.globalState.get('aiConfigured', false);

    if (!hasConfigured) {
        showAISetupWizard(context);
    }
}

async function showAISetupWizard(context: vscode.ExtensionContext) {
    const result = await vscode.window.showInformationMessage(
        'Welcome to Jupyter IDE! Would you like to set up AI coding assistance?',
        'Yes, Configure Now',
        'Learn More',
        'Skip'
    );

    if (result === 'Yes, Configure Now') {
        await configureAIAssistant(context);
    } else if (result === 'Learn More') {
        vscode.env.openExternal(vscode.Uri.parse(
            'https://docs.jupyter-ide.org/ai-setup'
        ));
    }

    context.globalState.update('aiConfigured', true);
}

async function configureAIAssistant(context: vscode.ExtensionContext) {
    // Step 1: Choose provider
    const provider = await vscode.window.showQuickPick([
        {
            label: '$(rocket) OpenRouter',
            detail: 'Access 100+ models with single API key (Recommended)',
            value: 'openrouter'
        },
        {
            label: '$(key) Direct Provider',
            detail: 'Use API key directly from Anthropic, OpenAI, etc.',
            value: 'direct'
        },
        {
            label: '$(server) Local Models',
            detail: 'Use Ollama for privacy-focused local AI',
            value: 'ollama'
        }
    ], {
        placeHolder: 'Choose AI provider'
    });

    if (!provider) return;

    if (provider.value === 'openrouter') {
        await configureOpenRouter(context);
    } else if (provider.value === 'ollama') {
        await configureOllama(context);
    }
}

async function configureOpenRouter(context: vscode.ExtensionContext) {
    // Step 1: Check if user has API key
    const hasKey = await vscode.window.showQuickPick([
        { label: 'I have an API key', value: true },
        { label: 'I need to create one', value: false }
    ], {
        placeHolder: 'Do you have an OpenRouter API key?'
    });

    if (!hasKey?.value) {
        await vscode.env.openExternal(
            vscode.Uri.parse('https://openrouter.ai/keys')
        );
        vscode.window.showInformationMessage(
            'Create your API key, then run "Configure AI Assistant" again'
        );
        return;
    }

    // Step 2: Get API key
    const apiKey = await vscode.window.showInputBox({
        prompt: 'Paste your OpenRouter API key',
        password: true,
        validateInput: (value) => {
            if (!value || value.length < 20) {
                return 'Please enter a valid API key';
            }
            return null;
        }
    });

    if (!apiKey) return;

    // Step 3: Choose default model
    const model = await vscode.window.showQuickPick([
        {
            label: '$(zap) DeepSeek Coder',
            detail: 'FREE - Best free model for code',
            value: 'deepseek/deepseek-coder:free'
        },
        {
            label: '$(star) Claude 3.5 Sonnet',
            detail: 'Premium - Best overall ($3/M tokens)',
            value: 'anthropic/claude-3.5-sonnet'
        },
        {
            label: '$(rocket) GPT-4 Turbo',
            detail: 'Premium - Fast and capable ($10/M tokens)',
            value: 'openai/gpt-4-turbo'
        }
    ], {
        placeHolder: 'Choose default AI model'
    });

    if (!model) return;

    // Step 4: Save configuration
    await saveAIConfig({
        provider: 'openrouter',
        apiKey: apiKey,
        model: model.value
    });

    vscode.window.showInformationMessage(
        '✅ AI coding assistant configured! Try pressing Ctrl+L to chat.'
    );
}

async function saveAIConfig(config: any) {
    const fs = require('fs');
    const os = require('os');
    const path = require('path');

    // Update Continue.dev config
    const continueConfigPath = path.join(
        os.homedir(),
        '.continue',
        'config.json'
    );

    const continueConfig = {
        models: [{
            title: "Default Model",
            provider: config.provider,
            model: config.model,
            apiKey: config.apiKey,
            apiBase: "https://openrouter.ai/api/v1"
        }],
        tabAutocompleteModel: {
            title: "Autocomplete",
            provider: config.provider,
            model: config.model.includes(':free')
                ? config.model
                : 'deepseek/deepseek-coder:free',
            apiKey: config.apiKey,
            apiBase: "https://openrouter.ai/api/v1"
        }
    };

    // Ensure directory exists
    fs.mkdirSync(path.dirname(continueConfigPath), { recursive: true });

    // Write config
    fs.writeFileSync(
        continueConfigPath,
        JSON.stringify(continueConfig, null, 2)
    );

    // Also save to environment (for Jupyter AI)
    const envPath = path.join(os.homedir(), '.jupyter-ide', '.env');
    fs.mkdirSync(path.dirname(envPath), { recursive: true });
    fs.writeFileSync(envPath, `OPENROUTER_API_KEY=${config.apiKey}\n`);
}
```

### Phase 4: Update Build Scripts

Add AI extension bundling to `build-jupyter-ide.sh`:

```bash
#!/bin/bash
set -e

# ... existing code ...

# Download AI extensions
echo "Downloading AI coding extensions..."
wget https://open-vsx.org/api/Continue/continue/latest/file \
    -O bundled-extensions/continue.vsix

# Copy AI setup files
echo "Adding AI configuration templates..."
cp continue-config-template.json "$VSCODE_DIR/resources/app/"
cp setup_jupyter_ai.py "$VSCODE_DIR/resources/app/"

# Update product.json to include AI extensions
echo "Configuring AI extensions in product.json..."
# ... add to product.json ...

echo "AI coding features configured!"
```

---

## 8. User Experience Design

### First Launch Experience

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│         Welcome to Jupyter IDE! 🎉                  │
│                                                     │
│   Your Python and Notebook Development             │
│   Environment with AI Superpowers                  │
│                                                     │
│                                                     │
│   ✓ Jupyter Notebooks                              │
│   ✓ Python Development                             │
│   ✓ AI Coding Assistant                            │
│                                                     │
│                                                     │
│   Would you like to enable AI coding assistance?   │
│                                                     │
│   [ Configure AI Now ]  [ Learn More ]  [ Skip ]   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Configuration Wizard Flow

```
Step 1: Choose Provider
┌─────────────────────────────────────┐
│ Select AI Provider:                 │
│                                     │
│ ○ OpenRouter (Recommended)          │
│   Access 100+ models, many free    │
│                                     │
│ ○ Direct Provider                   │
│   Use Anthropic, OpenAI, etc.      │
│                                     │
│ ○ Local Models (Ollama)             │
│   Privacy-focused, offline         │
│                                     │
│      [ Next ]       [ Cancel ]      │
└─────────────────────────────────────┘

Step 2: API Key (OpenRouter)
┌─────────────────────────────────────┐
│ OpenRouter API Key                  │
│                                     │
│ Don't have one?                     │
│ [ Create Free Account ]             │
│                                     │
│ Paste your API key:                 │
│ ┌─────────────────────────────────┐ │
│ │ ••••••••••••••••••••••••        │ │
│ └─────────────────────────────────┘ │
│                                     │
│      [ Next ]       [ Back ]        │
└─────────────────────────────────────┘

Step 3: Choose Model
┌─────────────────────────────────────┐
│ Select Default AI Model:            │
│                                     │
│ ○ DeepSeek Coder (FREE)             │
│   Best free model for coding       │
│                                     │
│ ○ Claude 3.5 Sonnet ($3/M tokens)   │
│   Best overall performance         │
│                                     │
│ ○ GPT-4 Turbo ($10/M tokens)        │
│   Fast and capable                 │
│                                     │
│      [ Finish ]     [ Back ]        │
└─────────────────────────────────────┘

Step 4: Success
┌─────────────────────────────────────┐
│ ✅ AI Coding Assistant Ready!       │
│                                     │
│ Try these features:                 │
│                                     │
│ • Ctrl+L - Open AI Chat             │
│ • Tab - AI Autocomplete             │
│ • Ctrl+I - Inline Edit              │
│                                     │
│ Free models included:               │
│ • DeepSeek Coder                    │
│ • Llama 3 8B                        │
│                                     │
│         [ Start Coding! ]           │
└─────────────────────────────────────┘
```

### In-Editor Experience

```python
# User types comment:
# create a function to calculate fibonacci

# AI suggests (press Tab to accept):
def fibonacci(n):
    """Calculate the nth Fibonacci number."""
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
```

```python
# In Jupyter Notebook:
%%ai claude-3.5-sonnet
Analyze this dataset and create a visualization showing the correlation
between variables
```

### Settings UI

Add to VSCode Settings UI:

```
Jupyter IDE: AI Configuration
├── Provider
│   ├── OpenRouter (default)
│   ├── Anthropic
│   ├── OpenAI
│   └── Ollama (local)
├── API Key
│   └── [••••••••••] (Change)
├── Default Model
│   ├── DeepSeek Coder (free)
│   ├── Claude 3.5 Sonnet
│   └── GPT-4 Turbo
├── Features
│   ├── ☑ Enable Autocomplete
│   ├── ☑ Enable Chat
│   └── ☑ Enable Inline Editing
└── Advanced
    ├── Custom API Base URL
    ├── Temperature
    └── Max Tokens
```

---

## 9. Documentation for Users

### Quick Start Guide

Create `AI_QUICKSTART.md`:

```markdown
# AI Coding Assistant Quick Start

## What You Get

✨ **AI-Powered Features:**
- Code completion as you type
- Chat with AI about your code
- Generate code from comments
- Explain complex code
- Fix bugs and errors
- Generate tests
- Refactor code

## Setup (2 minutes)

### Option 1: OpenRouter (Recommended)

1. **Create free account:** https://openrouter.ai
2. **Get API key:** https://openrouter.ai/keys
3. **Configure in IDE:**
   - Press `Ctrl+Shift+P`
   - Type "Configure AI Assistant"
   - Paste your API key
   - Choose a model (DeepSeek is free!)

### Option 2: Local Models (Privacy-Focused)

1. **Install Ollama:** https://ollama.ai
2. **Download model:** `ollama pull deepseek-coder`
3. **Configure in IDE:**
   - Press `Ctrl+Shift+P`
   - Type "Configure AI Assistant"
   - Select "Ollama"

## Usage

### Code Completion
Just start typing - AI will suggest completions
- Press `Tab` to accept
- Press `Esc` to dismiss

### AI Chat
- Press `Ctrl+L` to open chat
- Ask questions about code
- Request code generation
- Get explanations

### Inline Editing
- Select code
- Press `Ctrl+I`
- Describe changes
- AI updates code

### Notebook Magic Commands
```python
%%ai claude-3.5-sonnet
Write a function to process this data
```

## Free Models

These models are completely free on OpenRouter:
- `deepseek/deepseek-coder:free` - Best for code
- `meta-llama/llama-3-8b-instruct:free` - General purpose
- `mistralai/mistral-7b-instruct:free` - Fast responses

## Tips

💡 **Be Specific:** Better prompts = better results
💡 **Iterate:** Refine AI output with follow-up requests
💡 **Review:** Always review AI-generated code
💡 **Learn:** Use AI explanations to learn new concepts

## Cost Management

- Free models: $0 (unlimited)
- Premium models: Pay per use
- Check usage: https://openrouter.ai/activity
- Set limits in OpenRouter dashboard

## Troubleshooting

**"API key invalid"**
- Verify key at https://openrouter.ai/keys
- Check for extra spaces
- Try creating new key

**"Model not found"**
- Check model name spelling
- Verify model availability
- Try different model

**"No completions appearing"**
- Check internet connection (if using cloud)
- Verify extension enabled
- Restart IDE

## Learn More

- OpenRouter Models: https://openrouter.ai/models
- Continue.dev Docs: https://docs.continue.dev
- Jupyter AI Docs: https://jupyter-ai.readthedocs.io
```

---

## 10. Summary & Recommendations

### Recommended Bundle Configuration

**Tier 1 (Pre-installed):**
1. ✅ **Continue.dev** - Primary AI coding assistant
2. ✅ **Jupyter AI** - Notebook-specific AI features

**Tier 2 (Recommended Extensions):**
3. ⭐ **Cline** - Advanced autonomous coding
4. ⭐ **GitHub Copilot** - For users with existing licenses

### Configuration Strategy

1. **Pre-configure Continue.dev** with OpenRouter template
2. **Bundle Jupyter AI** in Python environment
3. **Create setup wizard** for first launch
4. **Support environment variables** as alternative
5. **Provide comprehensive documentation**

### Key Benefits for Users

✅ **Choice:** Multiple AI providers, not locked to one
✅ **Cost-Effective:** Free models available, pay-as-you-go
✅ **Privacy Options:** Local models via Ollama
✅ **Powerful:** Best-in-class AI assistance
✅ **Integrated:** Works seamlessly with notebooks
✅ **Flexible:** Easy to switch models and providers

### Implementation Effort

**Phase 1 (Essential):** 1 week
- Bundle Continue.dev
- Create configuration templates
- Basic documentation

**Phase 2 (Enhanced):** 1 week
- Setup wizard UI
- Jupyter AI integration
- Advanced configuration

**Phase 3 (Polish):** 1 week
- User testing
- Documentation refinement
- Tutorial content

**Total:** 3 weeks additional to base VSCode build

### Success Metrics

- ✅ Users can configure AI in < 5 minutes
- ✅ Free models work out-of-box
- ✅ Configuration persists across sessions
- ✅ Works in both .py files and .ipynb notebooks
- ✅ Clear documentation for all features

---

## Conclusion

Integrating AI coding assistants with OpenRouter support is **highly feasible** and provides significant value to users. The recommended approach:

1. **Bundle Continue.dev** as primary AI assistant (open source, flexible)
2. **Include Jupyter AI** for notebook-specific features
3. **Pre-configure OpenRouter** support with setup wizard
4. **Support free models** for immediate use
5. **Document clearly** for user self-service

This gives users:
- 🚀 Professional AI coding assistance
- 💰 Cost-effective options (free models available)
- 🔒 Privacy options (local models)
- 🎯 Choice (100+ models via OpenRouter)
- 📚 Jupyter-native AI features

**Next Steps:**
1. Implement Continue.dev bundling
2. Create configuration wizard
3. Test with real users
4. Iterate based on feedback
