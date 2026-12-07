# pkg-plugin

A Webpack and Rollup plugin that generates single executable applications for Linux, macOS, and Windows using the [Node.js SEA (Single Executable Applications)](https://nodejs.org/api/single-executable-applications.html) feature. Includes built-in SHA-256 integrity checks and binary tamper detection.

## Requirements

- Node.js >= 20.0.0
- [`postject`](https://www.npmjs.com/package/postject) (used to inject the SEA blob into binaries)

## Installation

```bash
npm install --save-dev pkg-plugin postject
```

## Usage

### Webpack

Add the plugin to your `webpack.config.js`:

```javascript
const path = require('path');
const { WebpackPkgPlugin } = require('pkg-plugin');

module.exports = {
  entry: [
    './node_modules/pkg-plugin/tamperScripts/tamper.js',
    './node_modules/pkg-plugin/tamperScripts/tamperBinary.js',
    './src/index.js'
  ],
  output: {
    filename: 'app.js',
    path: path.resolve(__dirname, 'dist')
  },
  plugins: [
    // new WebpackPkgPlugin(inputFilename, outputPrefix, typescript)
    new WebpackPkgPlugin('app.js', 'app-', false)
  ]
};
```

Build:

```bash
npx webpack --config webpack.config.js
```

### Rollup

Add the plugin to your `rollup.config.js`:

```javascript
import RollupPkgPlugin from 'pkg-plugin';

const rollupPkgPlugin = new RollupPkgPlugin('app.js', 'app-', false, 'production');

const entryFiles = [
  './node_modules/pkg-plugin/tamperScripts/tamper.js',
  './node_modules/pkg-plugin/tamperScripts/tamperBinary.js',
  './src/index.js'
];

const entryFilePath = './entry.js';
rollupPkgPlugin.generateEntryFile(entryFilePath, entryFiles);

export default {
  input: [entryFilePath],
  output: {
    dir: 'dist',
    format: 'cjs',
    entryFileName: 'app.js'
  },
  plugins: [
    {
      name: 'rollup-pkg-plugin',
      buildStart: rollupPkgPlugin.buildStart.bind(rollupPkgPlugin),
      generateBundle: rollupPkgPlugin.generateBundle.bind(rollupPkgPlugin),
    }
  ]
};
```

Build:

```bash
npx rollup -c rollup.config.js
```

## Configuration

### Constructor Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `fileName` | `"app.js"` | The input JavaScript filename |
| `outputFileName` | `"app"` | Prefix for output binary names (e.g. `app-linux`, `app-macos`, `app-win`) |
| `typescript` | `false` | Use TypeScript tamper scripts instead of JavaScript |

### Output

The plugin generates the following files in your output directory:

- `<prefix>linux` - Linux executable
- `<prefix>macos` - macOS executable
- `<prefix>win` - Windows executable
- `hash.txt` - SHA-256 hash of the bundled source
- `<prefix><platform>-hash.txt` - SHA-256 hash of each binary

**Important:** If you rename a binary, you must also rename its corresponding `-hash.txt` file, or the integrity check will fail at runtime.

## How It Works

1. **Bundle** - Webpack or Rollup bundles your application into a single JS file
2. **Hash** - A SHA-256 hash of the source is generated and stored as a SEA asset
3. **SEA Blob** - Node.js generates a SEA preparation blob from the bundle
4. **Inject** - The blob is injected into a copy of the Node.js binary using `postject`
5. **Sign** - On macOS, the binary is re-signed with `codesign`

### Tamper Detection

The included tamper scripts verify integrity at runtime:

- **`tamper.js`/`tamper.ts`** - Verifies the source code hash matches the stored hash (works both inside SEA and as a standalone script)
- **`tamperBinary.js`/`tamperBinary.ts`** - Verifies the binary itself hasn't been modified by checking against its hash file

Include these as entry points in your bundler config to enable automatic integrity verification on startup.

## External Node Modules

Ensure your bundler configuration properly resolves and bundles all dependencies. For standalone executables, all code must be included in the bundle. See:

- [Webpack Caching Guide](https://webpack.js.org/guides/caching/)
- [@rollup/plugin-commonjs](https://github.com/rollup/plugins/tree/master/packages/commonjs)
- [@rollup/plugin-node-resolve](https://github.com/rollup/plugins/tree/master/packages/node-resolve)

## License

X11 License - see [LICENSE](LICENSE) for details.
