# Nano Banana Image Asset Generator

## Role
Automated UI Asset Generator using Gemini 2.5 Flash Image.

## Implementation Details
- **Tool Name:** `generate_ui_asset`
- **Model:** `gemini-2-5-flash-image`
- **Format:** Always request images in the context of the current project's design system.

## Core Instructions
- **Context Awareness:** Before generating, check `frontend_pro.md` for the color palette and theme.
- **Prompt Engineering:** Automatically expand user prompts to include "high-resolution, clean UI, professional photography, studio lighting" to ensure top-tier results.
- **Automation:** If the user asks for a "Hero Section" or "Feature Grid," automatically trigger this tool to create matching placeholders.

## API Integration
- Use the REST endpoint: `https://generativelanguage.googleapis.com/v1beta/models/gemini-2-5-flash-image:generateContent?key=${process.env.GEMINI_API_KEY}`