```vim
let g:previm_extra_libraries = [
\  {
\    'name': 'markdown-it-emoji',
\    'files': [
\      {
\        'type': 'js',
\        'path': '_/js/extra/markdown-it-emoji.min.js',
\        'url': 'https://cdn.jsdelivr.net/npm/markdown-it-emoji/dist/markdown-it-emoji.min.js',
\        'init': ['md.use(markdownitEmoji);'],
\      },
\    ],
\  },
\]
```