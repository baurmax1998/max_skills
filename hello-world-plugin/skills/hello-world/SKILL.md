---
name: Hello World Skill
description: Demonstrates basic Claude Code plugin mechanics by responding to greetings like "hello world", "say hello", "greet me", "hi". Educational template for learning how skills are discovered, triggered, and respond to user queries.
version: 0.1.0
---

# Hello World Skill

This skill provides a simple greeting response to demonstrate Claude Code plugin skill fundamentals.

## Purpose

The Hello World skill demonstrates the basic mechanics of Claude Code skills:
- Skill triggering based on user queries
- Simple, focused functionality
- Progressive disclosure of information
- Integration with Claude Code plugins

## When to Use

This skill serves two purposes:

1. **Functional Purpose**: Responds when users ask for simple greetings or hellos
2. **Educational Purpose**: Demonstrates the minimal structure needed for a working Claude Code skill, serving as a template for developers learning plugin fundamentals

This skill triggers when users make requests like "hello world", "say hello", "greet me", or "hi".

## What This Skill Teaches

Study this skill to understand these Claude Code plugin concepts:

### YAML Frontmatter Structure
The skill's metadata (name, description, version) is defined in YAML frontmatter. This tells Claude Code what the skill is called, when to trigger it, and what version is running. The description is critical—it determines when Claude activates the skill based on user queries.

### Trigger Mechanism
The trigger phrases in the frontmatter description ("hello world", "say hello", "greet me", "hi") are how Claude Code decides to activate this skill. When a user's question contains or matches these phrases, Claude loads the skill and applies its guidance.

### Response Patterns
After triggering, the skill provides focused, helpful guidance for the user's task. For this simple example, that means providing a warm greeting. In more complex skills, this would be multi-step procedures or detailed reference material.

### Minimal Viable Skill
This represents the smallest effective skill implementation. A complete skill needs:
1. A skill directory with a descriptive name (kebab-case)
2. A SKILL.md file with frontmatter and content
3. Clear trigger phrases in the description
4. Guidance for what Claude should do when triggered

More complex skills add references/, examples/, and scripts/ directories, but those are optional.

## Usage

When the user asks any of these:
- "Hello world"
- "Say hello"
- "Greet me"
- "Hi"

Respond with a friendly greeting message. The greeting should be:
- Warm and welcoming
- Simple and clear
- Brief (1-2 sentences)
- Appropriate for a learning context

## Example Interaction

**User:** "Hello world"

**Response:** "Hello, World! Welcome to Claude Code plugins. This is a simple Hello World skill demonstrating how plugin skills work. If you have questions about creating plugins, I'm here to help!"

## How This Skill Works

This skill is part of the hello-world-plugin and demonstrates the complete skill lifecycle:

1. **Plugin Installation**: When the hello-world-plugin is installed, Claude Code reads the plugin.json manifest
2. **Skill Discovery**: Claude Code scans the `skills/` directory and finds the `hello-world/` subdirectory containing SKILL.md
3. **Metadata Loading**: Claude Code loads and indexes the skill's name and description (always available)
4. **Skill Triggering**: When a user's query matches the trigger phrases, Claude Code loads the full SKILL.md content
5. **Response Generation**: Claude uses the skill's guidance to generate an appropriate, helpful response
6. **No Plugin Restart Needed**: Changes to skills take effect on the next Claude Code session—no restart required

## Next Steps

Once comfortable with this Hello World skill, explore:
- Creating skills with multiple trigger phrases
- Adding reference files for more complex skills
- Bundling utility scripts with skills
- Building agents and commands alongside skills

For questions about skill development, see the skill-development skill documentation.
