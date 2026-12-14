# Blue Wisdom AI Skills Repository

This repository contains a curated collection of AI skills, designed to act as system prompts, custom instructions, and behavior guidelines across various AI platforms (Gemini, ChatGPT, Claude, Grok, Qwen, Kimi, Copilot, etc.). 

By maintaining these skills in a central repository, Blue Wisdom ensures consistency in brand voice, operational workflows, and strategic output regardless of the AI tool being used.

## Skill directory

- [`bw-app-development`](bw-app-development/SKILL.md)
- [`bw-assessment-architect`](bw-assessment-architect/SKILL.md)
- [`bw-auditor`](bw-auditor/SKILL.md)
- [`bw-bd-sourcing-sm`](bw-bd-sourcing-sm/SKILL.md)
- [`bw-client-proposal-crafter`](bw-client-proposal-crafter/SKILL.md)
- [`bw-communications`](bw-communications/SKILL.md)
- [`bw-competitive-intelligence`](bw-competitive-intelligence/SKILL.md)
- [`bw-consistent-portrait-generator`](bw-consistent-portrait-generator/SKILL.md)
- [`bw-content-development`](bw-content-development/SKILL.md)
- [`bw-design-document-generator`](bw-design-document-generator/SKILL.md)
- [`bw-digital-asset-organizer`](bw-digital-asset-organizer/SKILL.md)
- [`bw-hr-automation-bot`](bw-hr-automation-bot/SKILL.md)
- [`bw-invoice-generator`](bw-invoice-generator/SKILL.md)
- [`bw-linkedin-master-system`](bw-linkedin-master-system/SKILL.md)
- [`bw-od-proposal-creater`](bw-od-proposal-creater/SKILL.md)
- [`bw-od-report-generator`](bw-od-report-generator/SKILL.md)
- [`bw-pdf-generator`](bw-pdf-generator/SKILL.md)
- [`bw-ppt-creation`](bw-ppt-creation/SKILL.md)
- [`bw-ptr-generator`](bw-ptr-generator/SKILL.md)
- [`bw-saas-analytics-engine`](bw-saas-analytics-engine/SKILL.md)
- [`bw-saas-bd-automation`](bw-saas-bd-automation/SKILL.md)
- [`bw-saas-coach-bot`](bw-saas-coach-bot/SKILL.md)
- [`bw-saas-content-pipeline`](bw-saas-content-pipeline/SKILL.md)
- [`bw-saas-culture-engine`](bw-saas-culture-engine/SKILL.md)
- [`bw-saas-onboarding-agent`](bw-saas-onboarding-agent/SKILL.md)
- [`bw-saas-pricing-advisor`](bw-saas-pricing-advisor/SKILL.md)
- [`bw-saas-product-manager`](bw-saas-product-manager/SKILL.md)
- [`bw-saas-subscription-manager`](bw-saas-subscription-manager/SKILL.md)
- [`bw-saas-white-label-manager`](bw-saas-white-label-manager/SKILL.md)
- [`bw-sourcing-skills`](bw-sourcing-skills/SKILL.md)
- [`bw-strategic-okr-manager`](bw-strategic-okr-manager/SKILL.md)
- [`bw-trainer-ops-coordinator`](bw-trainer-ops-coordinator/SKILL.md)
- [`generate-neeraj-portrait`](generate-neeraj-portrait/SKILL.md)

## 🛠️ How to Use These Skills

### Using in Gemini CLI
Copy or link the complete skill folder into `~/.gemini/skills/` for personal use or `.gemini/skills/` in a trusted workspace. Run `/skills list` in Gemini CLI to verify discovery. See [Managing Agent Skills](https://geminicli.com/docs/cli/using-agent-skills/).

### Using Across Other AI Platforms (ChatGPT, Claude, Grok, Qwen, Kimi, Copilot)
To use a skill in another platform:
1. Open the specific skill folder.
2. Open the `SKILL.md` file.
3. Copy the markdown content (ignoring the frontmatter at the top between the `---` dashes).
4. Paste the instructions into a supported configuration surface. Supply any referenced files and verify that the required tools and permissions are available.
   - **ChatGPT**: Paste into "Custom Instructions" or build a Custom GPT.
   - **Claude**: Create a "Project" and paste into the "Project Instructions".
   - **Qwen/Kimi/Grok**: Use it as the primary system prompt at the beginning of a conversation.

## 🔄 Updating & Modifying Skills

To update a skill:
1. Edit the relevant `SKILL.md` file in this repository.
2. Commit and push the changes to GitHub.
3. If using across other platforms, you will need to manually copy-paste the updated instructions into those respective platforms.

## 🔍 Searching and Forking External Skills
You can expand this repository by exploring GitHub for existing prompts:
1. Search GitHub for repositories like `Awesome-ChatGPT-Prompts` or `AI-System-Prompts`.
2. Find a relevant prompt, create a new folder in this repository, and add it as a `SKILL.md` file following the standard format.
3. Refine the prompt to match Blue Wisdom's specific context and tone.
