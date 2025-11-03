# Accessible Design System

Production-ready design system emphasizing accessibility, theming, and developer workflows with comprehensive WCAG compliance.

## Features

- **WCAG 2.1 AA Compliant**: All components meet accessibility standards
- **TypeScript Support**: Full type safety and developer experience
- **Themeable**: Flexible theming system supporting multiple color schemes
- **Storybook Integration**: Live component documentation and testing
- **Automated Testing**: Comprehensive test coverage

## Quick Start

```bash
npm install
npm run storybook
```

## Usage

```tsx
import { Button } from 'accessible-design-system';

function App() {
  return (
    <Button variant="primary" onClick={() => console.log('Clicked!')}>
      Click me
    </Button>
  );
}
```

## Development

```bash
# Start Storybook
npm run storybook

# Run tests
npm test

# Build library
npm run build

# Type checking
npm run type-check
```

## Components

- Button - Accessible button component with multiple variants
- Input - Form input with validation and accessibility features
- Modal - Accessible modal dialog
- And more...

## Accessibility

This design system is built with accessibility as a core principle:

- All components include proper ARIA attributes
- Keyboard navigation support
- Screen reader compatibility
- High contrast support
- Focus management

## Contributing

1. Follow the established coding standards
2. Ensure all components pass accessibility audits
3. Add Storybook stories for new components
4. Write comprehensive tests
5. Update documentation

## License

MIT
