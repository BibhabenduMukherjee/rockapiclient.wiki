# Rock API Client - Developer Wiki

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Core Components](#core-components)
- [Custom Hooks](#custom-hooks)
- [Utility Functions](#utility-functions)
- [Type Definitions](#type-definitions)
- [Development Setup](#development-setup)
- [Build & Distribution](#build--distribution)
- [Testing](#testing)
- [Contributing](#contributing)

## 🎯 Overview

Rock API Client is a powerful, cross-platform REST API testing tool built with Electron, React, and TypeScript. It provides a Postman-like interface for developers to test APIs with advanced features like collections, environments, themes, and code generation.

### Key Features
- **Multi-tab Request Interface**: Manage multiple API requests simultaneously
- **Collection Management**: Organize requests into logical groups
- **Environment Variables**: Support for multiple environments with variable substitution
- **Advanced Authentication**: Basic Auth, Bearer Token, JWT support
- **Request History**: Persistent storage with search and filtering
- **Code Generation**: Export requests as cURL, fetch, axios, HTTPie
- **Theme System**: 4 built-in themes + custom color customization
- **Keyboard Shortcuts**: Power-user productivity features
- **Request Templates**: Pre-built templates for common API patterns

## 🏗️ Architecture

### Tech Stack
- **Frontend**: React 18 + TypeScript
- **Desktop Framework**: Electron 28+
- **UI Library**: Ant Design 5.x
- **Bundling**: Webpack 5
- **Styling**: CSS Variables + Custom CSS
- **State Management**: React Hooks + Context
- **Testing**: Jest + React Testing Library

### Application Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Electron Main Process                    │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │   main.js       │  │   preload.js    │  │   IPC APIs   │ │
│  │   Window Mgmt   │  │   Security      │  │   File I/O   │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 Electron Renderer Process                  │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                React Application                        │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐ │ │
│  │  │    App.tsx  │  │ Components  │  │   Custom Hooks  │ │ │
│  │  │   Main App  │  │   UI Layer  │  │   State Mgmt    │ │ │
│  │  └─────────────┘  └─────────────┘  └─────────────────┘ │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 📁 Project Structure

```
rockapiclient/
├── src/                          # Source code
│   ├── components/               # React components
│   │   ├── AppTour.tsx          # Interactive onboarding
│   │   ├── AuthorizationTab.tsx # Auth configuration
│   │   ├── BodyTab.tsx          # Request body editor
│   │   ├── BookmarksPanel.tsx   # Bookmarked requests
│   │   ├── CommandPalette.tsx   # Quick command interface
│   │   ├── HeadersTab.tsx       # Headers editor
│   │   ├── HistorySearch.tsx    # Request history search
│   │   ├── MoodSelector.tsx     # UI mood customization
│   │   ├── RequestDiff.tsx      # Request comparison
│   │   ├── RequestDuplication.tsx # Request cloning
│   │   ├── RequestPanel.tsx     # Main request interface
│   │   ├── RequestTabs.tsx      # Multi-tab management
│   │   ├── RequestTemplates.tsx # Pre-built templates
│   │   ├── ResponseAnalytics.tsx # Performance metrics
│   │   ├── Sidebar.tsx          # Collection sidebar
│   │   ├── ThemeSettings.tsx    # Theme customization
│   │   └── VerticalSidebar.tsx  # Main navigation
│   ├── hooks/                   # Custom React hooks
│   │   ├── useBookmarks.ts      # Bookmark management
│   │   ├── useCollections.ts    # Collection CRUD
│   │   ├── useEnvironments.ts   # Environment variables
│   │   ├── useFirstLaunch.ts    # First-time setup
│   │   ├── useKeyboardShortcuts.ts # Keyboard shortcuts
│   │   └── useTheme.ts          # Theme management
│   ├── utils/                   # Utility functions
│   │   ├── codeGenerator.ts     # Code export utilities
│   │   └── requestSender.ts     # HTTP request handling
│   ├── types/                   # TypeScript definitions
│   │   └── reactour.d.ts        # React Tour types
│   ├── App.tsx                  # Main application component
│   ├── index.tsx                # Application entry point
│   ├── index.css                # Global styles
│   ├── theme.css                # Theme system styles
│   └── types.ts                 # Core type definitions
├── public/                      # Static assets
│   ├── icon.icns                # macOS icon
│   ├── icon.ico                 # Windows icon
│   ├── icon.png                 # Linux icon
│   └── index.html               # HTML template
├── tests/                       # Test files
│   ├── components/              # Component tests
│   ├── utils/                   # Utility tests
│   └── setup.ts                 # Test configuration
├── scripts/                     # Build scripts
│   └── release.sh               # Release automation
├── main.js                      # Electron main process
├── preload.js                   # Electron preload script
├── webpack.config.js            # Webpack configuration
├── package.json                 # Dependencies and scripts
└── tsconfig.json               # TypeScript configuration
```

## 🧩 Core Components

### Main Application (`App.tsx`)
The central component that orchestrates the entire application:

**Key Responsibilities:**
- State management for requests, history, and UI
- Request/response handling
- Keyboard shortcut management
- Modal and overlay coordination

**State Management:**
```typescript
// Request management (Postman-like tabs)
const [requests, setRequests] = useState<ApiRequest[]>([]);
const [activeRequestKey, setActiveRequestKey] = useState<string>('');

// Response state
const [responseText, setResponseText] = useState<string>('');
const [responseMeta, setResponseMeta] = useState<ResponseMeta>({});

// History and filtering
const [history, setHistory] = useState<HistoryItem[]>([]);
const [filteredHistory, setFilteredHistory] = useState<HistoryItem[]>([]);
```

### Request Panel (`RequestPanel.tsx`)
The main interface for building and sending API requests:

**Features:**
- HTTP method selection
- URL input with query parameters
- Headers management
- Authentication configuration
- Request body editor (JSON, form-data, URL-encoded)
- Response display with metadata

**Key Props:**
```typescript
interface RequestPanelProps {
  request: ApiRequest;
  onRequestChange: (request: ApiRequest) => void;
  onSendRequest: () => void;
  onDuplicateRequest: (request: ApiRequest) => void;
  history: HistoryItem[];
  isSending: boolean;
  hasValidationError: boolean;
  responseText: string;
  responseMeta: ResponseMeta;
  activeContentTab: string;
  onContentTabChange: (tab: string) => void;
  responseTimeData: ResponseTimeData[];
}
```

### Vertical Sidebar (`VerticalSidebar.tsx`)
The main navigation component providing access to:

**Navigation Tabs:**
- **Collections**: Organize requests into logical groups
- **Environments**: Manage environment variables
- **History**: View and search request history
- **Bookmarks**: Access saved favorite requests

**Key Features:**
- Collection CRUD operations
- Environment variable management
- History search and filtering
- Bookmark management
- Request organization

### Command Palette (`CommandPalette.tsx`)
A powerful quick-access interface for all application features:

**Available Commands:**
- Send Request (`Ctrl+Enter`)
- Save Collection (`Ctrl+S`)
- Focus URL Field (`Ctrl+L`)
- Focus Params Tab (`Ctrl+P`)
- Focus Headers Tab (`Ctrl+H`)
- Focus Body Tab (`Ctrl+B`)
- Switch to History (`Ctrl+Shift+H`)
- Switch to Collections (`Ctrl+Shift+C`)
- Switch to Environments (`Ctrl+Shift+E`)

### Request Templates (`RequestTemplates.tsx`)
Pre-built request templates for common API patterns:

**Template Categories:**
- **REST API**: CRUD operations for users, products
- **E-commerce**: Product catalog, order management
- **Social Media**: Posts, feeds, user interactions
- **Cloud Services**: File upload, storage management
- **Authentication**: Login, token refresh, OAuth flows

### Theme Settings (`ThemeSettings.tsx`)
Comprehensive theme customization system:

**Built-in Themes:**
- **Light**: Clean, professional appearance
- **Dark**: Easy on the eyes for extended use
- **High Contrast**: Accessibility-focused design
- **Blue Ocean**: Calming blue color scheme

**Customization Options:**
- Color scheme customization
- Font family and size
- Layout spacing and border radius
- Sidebar width

## 🎣 Custom Hooks

### `useCollections`
Manages collection CRUD operations and persistence:

```typescript
export function useCollections() {
  const [collections, setCollections] = useState<Collection[]>([]);
  const [loading, setLoading] = useState(true);

  const addCollection = (name: string) => { /* ... */ };
  const addRequest = (collectionKey: string, request: Omit<ApiRequest, 'key'>) => { /* ... */ };
  const renameNode = (key: string, newName: string) => { /* ... */ };
  const deleteNode = (key: string) => { /* ... */ };

  return { collections, loading, addCollection, addRequest, renameNode, deleteNode };
}
```

### `useEnvironments`
Handles environment variable management:

```typescript
export function useEnvironments() {
  const [state, setState] = useState<EnvironmentsState>({ activeKey: undefined, items: [] });
  
  const addEnvironment = (name: string) => { /* ... */ };
  const removeEnvironment = (key: string) => { /* ... */ };
  const setActiveEnvironment = (key?: string) => { /* ... */ };
  const updateVariables = (key: string, variables: Record<string, string>) => { /* ... */ };

  return { state, loading, addEnvironment, removeEnvironment, setActiveEnvironment, updateVariables };
}
```

### `useTheme`
Comprehensive theme management system:

```typescript
export function useTheme() {
  const [settings, setSettings] = useState<ThemeSettings>(defaultSettings);
  
  const setTheme = (themeName: string) => { /* ... */ };
  const setCustomTheme = (customTheme: Theme) => { /* ... */ };
  const updateSettings = (updates: Partial<ThemeSettings>) => { /* ... */ };
  const resetToDefault = () => { /* ... */ };

  return { settings, themes, currentTheme, setTheme, setCustomTheme, updateSettings, resetToDefault };
}
```

### `useKeyboardShortcuts`
Manages keyboard shortcuts for power-user productivity:

```typescript
export function useKeyboardShortcuts({
  onSendRequest,
  onSaveCollection,
  onOpenCommandPalette,
  onFocusUrl,
  onFocusParams,
  onFocusHeaders,
  onFocusBody
}: UseKeyboardShortcutsProps) {
  // Keyboard shortcut handling logic
}
```

### `useBookmarks`
Manages bookmark functionality:

```typescript
export function useBookmarks() {
  const [bookmarks, setBookmarks] = useState<BookmarkedRequest[]>([]);
  
  const addBookmark = (request: ApiRequest, tags: string[] = []) => { /* ... */ };
  const removeBookmark = (request: ApiRequest) => { /* ... */ };
  const isBookmarked = (request: ApiRequest) => { /* ... */ };
  const updateBookmarkTags = (request: ApiRequest, tags: string[]) => { /* ... */ };

  return { bookmarks, addBookmark, removeBookmark, isBookmarked, updateBookmarkTags };
}
```

### `useFirstLaunch`
Handles first-time user experience:

```typescript
export function useFirstLaunch() {
  const [isFirstLaunch, setIsFirstLaunch] = useState(false);
  const [isChecking, setIsChecking] = useState(true);
  
  const markAsLaunched = () => { /* ... */ };

  return { isFirstLaunch, isChecking, markAsLaunched };
}
```

## 🛠️ Utility Functions

### `requestSender.ts`
Core HTTP request handling functionality:

```typescript
export interface RequestConfig {
  method: string;
  url: string;
  paramsJson: string;
  headers: Array<{key: string, value: string, enabled: boolean}>;
  auth: AuthConfig;
  bodyType: string;
  rawBodyType: string;
  rawBody: string;
  formData: Array<{key: string, value: string, enabled: boolean}>;
  urlEncoded: Array<{key: string, value: string, enabled: boolean}>;
  activeEnvVars: Record<string, string>;
}

export const sendRequest = async (
  config: RequestConfig,
  signal: AbortSignal
): Promise<{
  responseText: string;
  responseMeta: ResponseMeta;
  historyItem: HistoryItem;
}> => {
  // HTTP request implementation
};
```

**Key Features:**
- Environment variable substitution
- Multiple authentication methods
- Request body handling (JSON, form-data, URL-encoded)
- Response metadata collection
- Error handling and timeout support

### `codeGenerator.ts`
Code generation for multiple formats:

```typescript
export type CodeGenType = 'curl' | 'fetch' | 'axios' | 'httpie';

export const generateCode = (config: CodeGenConfig, type: CodeGenType): string => {
  // Code generation logic for different formats
};
```

**Supported Formats:**
- **cURL**: Command-line HTTP client
- **fetch**: Native JavaScript fetch API
- **axios**: Popular HTTP client library
- **HTTPie**: User-friendly HTTP client

## 📝 Type Definitions

### Core Types (`types.ts`)

```typescript
export interface ApiRequest {
  key: string;
  title: string;
  name?: string;
  method: 'GET' | 'POST' | 'PUT' | 'DELETE' | 'PATCH' | 'HEAD' | 'OPTIONS';
  url: string;
  params?: Record<string, string>;
  headers?: Record<string, string>;
  body?: string;
  collectionKey?: string;
  bodyType?: 'none' | 'raw' | 'form-data' | 'url-encoded';
  rawBodyType?: 'json' | 'text' | 'xml' | 'html';
  formData?: Array<{key: string, value: string, enabled: boolean}>;
  urlEncoded?: Array<{key: string, value: string, enabled: boolean}>;
  auth?: {
    type: 'none' | 'basic' | 'bearer' | 'jwt';
    basic: { username: string; password: string };
    bearer: { token: string };
    jwt: { token: string };
  };
}

export interface Collection {
  key: string;
  title: string;
  requests: ApiRequest[];
}

export interface HistoryItem {
  id: string;
  method: ApiRequest['method'];
  url: string;
  status: number | null;
  durationMs: number;
  timestamp: number;
  request: Pick<ApiRequest, 'params' | 'headers' | 'body'>;
  response: {
    headers: Record<string, string>;
    body: string;
  } | null;
}

export interface EnvironmentItem {
  key: string;
  name: string;
  variables: Record<string, string>;
}

export interface EnvironmentsState {
  activeKey?: string;
  items: EnvironmentItem[];
}
```

## 🚀 Development Setup

### Prerequisites
- Node.js 16+
- npm or yarn
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/BibhabenduMukherjee/rockapiclient.git
cd rockapiclient

# Install dependencies
npm install

# Start development server
npm run dev
```

### Available Scripts

```bash
# Development
npm run dev          # Start with hot reload
npm start           # Start Electron app
npm run build       # Build for production

# Testing
npm test            # Run tests
npm run test:watch  # Run tests in watch mode
npm run test:coverage # Run tests with coverage

# Linting
npm run lint        # Run ESLint

# Distribution
npm run dist        # Build for all platforms
npm run dist:mac    # Build for macOS
npm run dist:win    # Build for Windows
npm run dist:linux  # Build for Linux
```

### Development Workflow

1. **Start Development Server:**
   ```bash
   npm run dev
   ```
   This starts Webpack in watch mode and launches Electron.

2. **Make Changes:**
   - Edit files in `src/`
   - Webpack automatically rebuilds
   - Electron reloads the application

3. **Run Tests:**
   ```bash
   npm test
   ```

4. **Build for Production:**
   ```bash
   npm run build
   npm run dist
   ```

## 📦 Build & Distribution

### Webpack Configuration
The project uses Webpack 5 with the following features:
- TypeScript compilation with Babel
- CSS processing with PostCSS
- Hot module replacement for development
- Code splitting and optimization for production

### Electron Builder Configuration
Electron Builder is configured for cross-platform distribution:

**macOS:**
- DMG installer for Intel and Apple Silicon
- ZIP archive for distribution
- Code signing support

**Windows:**
- NSIS installer with custom options
- ZIP archive for distribution
- Desktop and Start Menu shortcuts

**Linux:**
- AppImage for universal compatibility
- DEB package for Debian-based systems
- Custom maintainer information

### Build Process

```bash
# Build the React application
npm run build

# Package for distribution
npm run dist

# Platform-specific builds
npm run dist:mac    # macOS only
npm run dist:win    # Windows only
npm run dist:linux  # Linux only
```

## 🧪 Testing

### Test Structure
```
tests/
├── components/          # Component tests
│   └── RequestTabs.test.tsx
├── utils/              # Utility tests
│   ├── codeGenerator.test.ts
│   └── requestSender.test.ts
├── main.test.js        # Main process tests
├── simple.test.ts      # Basic functionality tests
└── setup.ts            # Test configuration
```

### Testing Framework
- **Jest**: Test runner and assertion library
- **React Testing Library**: Component testing utilities
- **@testing-library/user-event**: User interaction simulation

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage

# Run specific test file
npm test RequestTabs.test.tsx
```

### Test Configuration
Tests are configured in `jest.config.js`:
- TypeScript support with ts-jest
- JSDOM environment for React testing
- Coverage reporting
- Setup files for test environment

## 🤝 Contributing

### Development Guidelines

1. **Code Style:**
   - Use TypeScript for all new code
   - Follow existing component patterns
   - Use meaningful variable and function names
   - Add JSDoc comments for public APIs

2. **Component Development:**
   - Create focused, single-responsibility components
   - Use proper TypeScript interfaces
   - Implement proper error handling
   - Add accessibility features

3. **State Management:**
   - Use custom hooks for complex logic
   - Keep state as local as possible
   - Use proper dependency arrays in useEffect

4. **Testing:**
   - Write tests for new components
   - Test user interactions, not implementation details
   - Aim for good test coverage
   - Use descriptive test names

### Pull Request Process

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes following the coding standards
4. Add tests for new functionality
5. Run the test suite: `npm test`
6. Commit your changes: `git commit -m 'Add amazing feature'`
7. Push to the branch: `git push origin feature/amazing-feature`
8. Open a Pull Request

### Code Review Checklist

- [ ] TypeScript types are properly defined
- [ ] Error handling is comprehensive
- [ ] Performance implications considered
- [ ] Accessibility features included
- [ ] Tests cover new functionality
- [ ] Documentation updated
- [ ] Code follows existing patterns
- [ ] No console.log statements in production code

## 📚 Additional Resources

### Documentation
- [README.md](./README.md) - Project overview and features
- [DEVELOPER_GUIDE.md](./DEVELOPER_GUIDE.md) - Detailed development guide
- [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) - Quick reference for developers
- [KEYBOARD_SHORTCUTS_TEST.md](./KEYBOARD_SHORTCUTS_TEST.md) - Keyboard shortcuts guide

### External Dependencies
- [Electron Documentation](https://electronjs.org/docs)
- [React Documentation](https://reactjs.org/docs)
- [Ant Design Components](https://ant.design/components/overview)
- [TypeScript Handbook](https://www.typescriptlang.org/docs)

### Community
- [GitHub Issues](https://github.com/BibhabenduMukherjee/rockapiclient/issues) - Bug reports and feature requests
- [GitHub Discussions](https://github.com/BibhabenduMukherjee/rockapiclient/discussions) - Community discussions
- [Releases](https://github.com/BibhabenduMukherjee/rockapiclient/releases) - Latest releases and changelog

---

**Made with ❤️ for developers who love clean, efficient API testing tools.**
