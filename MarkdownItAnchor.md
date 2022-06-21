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

If you want topic-of-contents lists.

```vim
let g:previm_extra_libraries = [
\  {
\    'name': 'markdown-it-anchor',
\    'enabled': v:true,
\    'files': [
\      {
\        'type': 'js',
\        'path': '_/js/extra/markdown-it-anchor.min.js',
\        'url': 'https://cdn.jsdelivr.net/npm/markdown-it-anchor@latest/dist/markdownItAnchor.umd.js',
\        'init': ['md.use(markdownItAnchor);'],
\      },
\    ],
\  },
\  {
\    'name': 'markdown-it-toc-done-right',
\    'enabled': v:true,
\    'files': [
\      {
\        'type': 'js',
\        'path': '_/js/extra/markdown-toc-done-right.min.js',
\        'url': 'https://raw.githubusercontent.com/nagaozen/markdown-it-toc-done-right/master/dist/markdownItTocDoneRight.umd.js',
\        'init': [
\          'md.use(markdownItTocDoneRight, { slugify: encodeURIComponent, placeholder: '''', callback: function(html, ast) {',
\          '  const toc = document.createElement(''div'');',
\          '  toc.innerHTML = html;',
\          '  document.querySelector(''#header'').appendChild(toc);',
\          '}});'
\        ],
\        'code': [
\          'for (const link of document.querySelectorAll(''a.header-anchor'')) {',
\          '  link.target=''_self'';',
\          '};',
\          'for (const link of document.querySelectorAll(''.table-of-contents a'')) {',
\          '  link.target=''_self'';',
\          '};',
\        ],
\      },
\    ],
\  },
\]
```