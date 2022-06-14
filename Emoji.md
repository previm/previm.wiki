```vim
let g:previm_extra_libraries = [
\  {
\    'name': 'markdown-it-emoji',
\    'files': [
\      {
\        'type': 'js',
\        'path': '_/js/extra/markdown-it-emoji.min.js',
\        'url': 'https://raw.githubusercontent.com/markdown-it/markdown-it-emoji/master/dist/markdown-it-emoji.min.js',
\        'init': ['md.use(markdownitEmoji);'],
\      },
\    ],
\  },
\]
```