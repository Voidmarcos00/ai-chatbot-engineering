# Architecture

The application is organized into UI, service, core, and LLM provider layers.

- `app/main.py` - Streamlit entry point
- `app/ui/` - User interface components
- `app/services/` - Application use cases and workflows
- `app/core/` - Shared domain logic
- `app/llm/` - Local and external LLM provider integrations
- `config/` - Environment and application settings
