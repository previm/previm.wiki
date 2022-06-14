```vim
let g:previm_extra_libraries = [
\  {
\    'name': 'markdown-it-anchor',
\    'files': [
\      {
\        'type': 'js',
\        'path': '_/js/extra/markdown-it-anchor.min.js',
\        'url': 'https://cdn.jsdelivr.net/npm/markdown-it-anchor@latest/dist/markdownItAnchor.umd.js',
\        'init': ['md.use(markdownItAnchor);'],
\      },
\    ],
\  },
\]
```