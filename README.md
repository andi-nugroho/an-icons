<div align="center">

![Preview](/imgs/an-icons-banner-ts.png)

![npm version](https://img.shields.io/npm/v/an-icons)
![npm downloads](https://img.shields.io/npm/dm/an-icons)
![license](https://img.shields.io/github/license/andi-nugroho/an-icons)
![bundle size](https://img.shields.io/bundlephobia/minzip/an-icons)

**A modern, lightweight React icon library with beautiful SVG icons**

Built with React • Optimized for Production

[Live Demo](https://an-icons.vercel.app) • [Browse Icons](#-available-icons) • [Documentation](#-usage) • [Contributing](#-contributing)

</div>

---

## ✨ Features

- 🎨 **5,600+ Icons** - Massive collection covering all your UI needs
- ⚡ **Tree-shakable** - Only include the icons you actually use
- 🛠️ **Fully Customizable** - Easily change size, color, and stroke width via props
- 📐 **Multiple Variants** - Linear, Bold, and Mini styles for every icon
- 📦 **Zero Dependencies** - Lightweight and fast
- 📱 **Responsive** - Built-in support for different sizes (24px standard, 16px mini)

## 📦 Installation

```bash
npm install an-icons
```

## 🚀 Quick Start

```jsx
import { NoteTextLinear } from "an-icons";

function App() {
  return (
    <div>
      <NoteTextLinear />
      
      {/* With custom size and color */}
      <NoteTextLinear size={32} color="#8b5cf6" />
    </div>
  );
}
```

## 🎨 Props & Customization

All icon components accept the following props:

| Prop | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `size` | `number \| string` | `24` | Icon width and height (px or any CSS unit) |
| `color` | `string` | `"#292D32"` | Icon color (any valid CSS color) |
| `className` | `string` | `""` | Additional CSS class names |

## 📂 Project Structure

- `src/icons/components`: Individual icon components
- `src/icons/index.js`: Main entry point for icon exports
- `src/App.jsx`: Preview application source code
- `dist/`: Compiled library files (ES modules)

## 🤝 Contributing

We welcome contributions from developers of all skill levels! Here's how you can help make Anicons even better:

- 🎨 **Add Icons** - Help us expand our collection
- 🐛 **Report Bugs** - Found an issue? [Open a bug report](https://github.com/andi-nugroho/an-icons/issues/new)
- 📝 **Documentation** - Help us improve our guides
- 🔧 **Fix Issues** - Browse [open issues](https://github.com/andi-nugroho/an-icons/issues) and submit fixes
- 🐦 **Share** - Spread the word about Anicons

Please read our [**CONTRIBUTING.md**](https://github.com/andi-nugroho/an-icons/blob/main/CONTRIBUTING.md) for detailed guidelines.

### Development Workflow

1. **Fork** the repository
2. **Clone** your fork: `git clone https://github.com/andi-nugroho/an-icons.git`
3. **Install** dependencies: `npm install`
4. **Start** dev server: `npm run dev`
5. **Make** your changes
6. **Lint** your code: `npm run lint`
7. **Build** the library: `npm run build:lib`
8. **Commit** with a clear message: `git commit -m "feat(icons): add calendar icon"`

## 📄 License

MIT License © 2025 [Anicons Contributors](https://github.com/andi-nugroho/an-icons/graphs/contributors)

---

<div align="center">

![Contributors](https://img.shields.io/github/contributors/andi-nugroho/an-icons)
![Last Commit](https://img.shields.io/github/last-commit/andi-nugroho/an-icons)
![Issues](https://img.shields.io/github/issues/andi-nugroho/an-icons)
![Pull Requests](https://img.shields.io/github/issues-pr/andi-nugroho/an-icons)

### 🔗 Links

- **📦 NPM Package:** [npmjs.com/package/an-icons](https://www.npmjs.com/package/an-icons)
- **🌐 Live Preview:** [an-icons.vercel.app](https://an-icons.vercel.app)
- **📚 Documentation:** [github.com/andi-nugroho/an-icons](https://github.com/andi-nugroho/an-icons)
- **🐛 Issues:** [github.com/andi-nugroho/an-icons/issues](https://github.com/andi-nugroho/an-icons/issues)
- **💬 Discussions:** [github.com/andi-nugroho/an-icons/discussions](https://github.com/andi-nugroho/an-icons/discussions)

[![Stargazers over time](https://starchart.cc/andi-nugroho/an-icons.svg?variant=adaptive)](https://starchart.cc/andi-nugroho/an-icons)

<div align="center">

  **Made with ❤️ by the open-source community**

  If you find this project useful, please consider giving it a ⭐ on GitHub!

</div>
