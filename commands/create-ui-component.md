---
description: Create a UI component with tests and Storybook story
argument-hint: component-name | description
args:
  - name: component-name
    description: Name of the component (PascalCase)
    required: true
  - description: description
    description: Description of what the component should do
    required: true
---
# Command Description

You are tasked with creating a reusable UI component following best practices for this Next.js 16 + React 19 + TypeScript project.

## Component Requirements

**Component Name**: {{component-name}}
**Description**: {{description}}

## Implementation Steps

1. **Create the component directory structure**:
   - Create `components/ui/` directory if it doesn't exist
   - Create a component directory: `components/ui/{{component-name}}/`
   - Inside the component directory, create:
     - Component file: `{{component-name}}.tsx`
     - Test file: `{{component-name}}.test.tsx`
     - Storybook story: `{{component-name}}.stories.tsx`

2. **Component Implementation** (`components/ui/{{component-name}}/{{component-name}}.tsx`):
   - Use TypeScript with proper type definitions
   - Follow React 19 best practices
   - Use 'use client' directive if the component needs client-side interactivity (useState, useEffect, event handlers)
   - Use Server Component by default if no client-side features are needed
   - Export a named export matching the component name
   - Use Tailwind CSS v4 for styling with the existing design system
   - Support common variant patterns using a `variant` prop if applicable
   - Make the component composable and reusable
   - Add JSDoc comments for the component and its props
   - Use `React.forwardRef` if the component needs ref forwarding
   - Support className prop for style customization using className merging

3. **Unit Tests** (`components/ui/{{component-name}}/{{component-name}}.test.tsx`):
   - Set up the testing environment if not already configured:
     - Check if Jest/Vitest and React Testing Library are installed
     - If not, install: `@testing-library/react`, `@testing-library/jest-dom`, and either `jest` or `vitest`
     - Create appropriate config files if needed (jest.config.js or vitest.config.ts)
   - Write comprehensive tests covering:
     - Component renders without crashing
     - Props are applied correctly
     - Different variants/states render correctly
     - User interactions work as expected (if applicable)
     - Accessibility requirements are met
     - Edge cases are handled
   - Aim for >80% code coverage
   - Use descriptive test names following the pattern: "should [expected behavior] when [condition]"

4. **Storybook Story** (`components/ui/{{component-name}}/{{component-name}}.stories.tsx`):
   - Set up Storybook if not already configured:
     - Check if Storybook is installed
     - If not, run: `npx storybook@latest init`
   - Create stories using Storybook 7+ CSF3 format
   - Include stories for:
     - Default state
     - All variants
     - Different sizes (if applicable)
     - Interactive states (hover, focus, disabled, etc.)
     - Edge cases (long text, empty state, etc.)
   - Add controls for interactive prop exploration
   - Include JSDoc descriptions for each story

5. **Export from index** (if `components/ui/index.ts` exists):
   - Add export for the new component

## Best Practices to Follow

- **Accessibility**: Ensure proper ARIA attributes, keyboard navigation, and semantic HTML
- **Performance**: Use React.memo if appropriate, avoid unnecessary re-renders
- **Styling**: Use Tailwind utility classes, support dark mode with `dark:` variants
- **Type Safety**: Leverage TypeScript for strong typing, use proper interface/type definitions
- **Composition**: Make components composable using children prop or compound component patterns
- **Consistency**: Match the existing code style in the project (see Hero.tsx, Footer.tsx, Projects.tsx)

## Testing Framework Selection

Choose the testing framework based on what's installed:

- If neither Jest nor Vitest is installed, prefer **Vitest** (faster, better ESM support, works well with Next.js 16)
- Install with: `pnpm add -D vitest @testing-library/react @testing-library/jest-dom @vitejs/plugin-react jsdom`

## After Creation

1. Verify all files are created correctly
2. Run the tests to ensure they pass
3. If Storybook is set up, verify the story renders correctly
4. Update the components/ui/index.ts to export the new component (create if doesn't exist)
5. Provide usage examples

## Output Format

After completing the task, provide:

1. Summary of files created
2. Test results
3. Usage example code snippet
4. Any additional setup steps needed (if testing/Storybook wasn't configured)
