# Kanban Project

## Business Requirements

Build an MVP of a Kanban-style project management web application with the following features:

- Single board with five fixed columns (columns can be renamed)
- Each card contains a title and description only
- Drag-and-drop functionality to move cards between columns
- Add new cards to any column; delete existing cards
- No additional features (archiving, search, filtering, etc.)
- Dummy data preloaded on initial load
- Focus on a polished, professional UI/UX with minimal complexity

## Technical Requirements

- Modern Next.js application using client-side rendering
- Project located in `frontend` subdirectory
- No data persistence or user management
- Use well-established libraries
- Keep implementation simple with emphasis on elegant design

## Color Palette

| Usage | Color |
|-------|-------|
| Accent lines, highlights | `#ecad0a` |
| Links, key sections | `#209dd7` |
| Submit buttons, primary actions | `#753991` |
| Main headings | `#032147` |
| Supporting text, labels | `#888888` |

## Implementation Plan

1. **Project Setup**
   - Scaffold Next.js application in `frontend` directory
   - Configure `.gitignore` and essential tooling
   - Set up unit testing framework

2. **Core Development**
   - Implement board with five columns
   - Build card components with title and details
   - Integrate drag-and-drop functionality
   - Add card creation and deletion features
   - Load dummy data on app initialization

3. **Testing & Quality Assurance**
   - Write comprehensive unit tests
   - Perform integration testing with Playwright
   - Fix identified issues

4. **Delivery**
   - Ensure all MVP requirements are satisfied
   - Confirm application runs without errors
   - Deliver fully functional application

## Coding Standards

- Use current stable versions of all libraries and follow modern practices
- Prioritize simplicity over complexity: no over-engineering, no unnecessary abstractions, no defensive code
- Exclude all emojis from documentation
- Keep documentation concise and functional