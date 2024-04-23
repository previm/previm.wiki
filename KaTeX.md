```vim
let g:previm_extra_libraries = [
\  {
\    'name': 'katex',
\    'files': [
\      {
\        'type': 'css',
\        'path': '_/js/extra/texmath.min.css',
\        'url': 'https://cdn.jsdelivr.net/npm/markdown-it-texmath/css/texmath.min.css',
\      },
\      {
\        'type': 'css',
\        'path': '_/css/extra/katex.min.css',
\        'url': 'https://cdn.jsdelivr.net/npm/katex@latest/dist/katex.min.css',
\        'code': [
\          'renderMathInElement(document.body)',
\        ],
\      },
\      {
\        'type': 'js',
\        'path': '_/js/extra/katex-auto-render.min.js',
\        'url': 'https://cdn.jsdelivr.net/npm/katex@latest/dist/contrib/auto-render.min.js',
\        'code': [
\          'renderMathInElement(document.body)',
\        ],
\      },
\      {
\        'type': 'font',
\        'path': '_/css/extra/fonts/KaTeX_Main-Regular.ttf',
\        'url': 'https://raw.githubusercontent.com/KaTeX/KaTeX/main/fonts/KaTeX_Main-Regular.ttf',
\      },
\      {
\        'type': 'font',
\        'path': '_/css/extra/fonts/KaTeX_Main-Regular.woff',
\        'url': 'https://raw.githubusercontent.com/KaTeX/KaTeX/main/fonts/KaTeX_Main-Regular.woff',
\      },
\      {
\        'type': 'font',
\        'path': '_/css/extra/fonts/KaTeX_Main-Regular.woff2',
\        'url': 'https://raw.githubusercontent.com/KaTeX/KaTeX/main/fonts/KaTeX_Main-Regular.woff2',
\      },
\      {
\        'type': 'font',
\        'path': '_/css/extra/fonts/KaTeX_Math-Italic.ttf',
\        'url': 'https://raw.githubusercontent.com/KaTeX/KaTeX/main/fonts/KaTeX_Math-Italic.ttf',
\      },
\      {
\        'type': 'font',
\        'path': '_/css/extra/fonts/KaTeX_Math-Italic.woff',
\        'url': 'https://raw.githubusercontent.com/KaTeX/KaTeX/main/fonts/KaTeX_Math-Italic.woff',
\      },
\      {
\        'type': 'font',
\        'path': '_/css/extra/fonts/KaTeX_Math-Italic.woff2',
\        'url': 'https://raw.githubusercontent.com/KaTeX/KaTeX/main/fonts/KaTeX_Math-Italic.woff2',
\      },
\      {
\        'type': 'font',
\        'path': '_/css/extra/fonts/KaTeX_Size2-Regular.ttf',
\        'url': 'https://raw.githubusercontent.com/KaTeX/KaTeX/main/fonts/KaTeX_Size2-Regular.ttf',
\      },
\      {
\        'type': 'font',
\        'path': '_/css/extra/fonts/KaTeX_Size2-Regular.woff',
\        'url': 'https://raw.githubusercontent.com/KaTeX/KaTeX/main/fonts/KaTeX_Size2-Regular.woff',
\      },
\      {
\        'type': 'font',
\        'path': '_/css/extra/fonts/KaTeX_Size2-Regular.woff2',
\        'url': 'https://raw.githubusercontent.com/KaTeX/KaTeX/main/fonts/KaTeX_Size2-Regular.woff2',
\      },
\      {
\        'type': 'font',
\        'path': '_/css/extra/fonts/KaTeX_Size3-Regular.ttf',
\        'url': 'https://raw.githubusercontent.com/KaTeX/KaTeX/main/fonts/KaTeX_Size3-Regular.ttf',
\      },
\      {
\        'type': 'font',
\        'path': '_/css/extra/fonts/KaTeX_Size3-Regular.woff',
\        'url': 'https://raw.githubusercontent.com/KaTeX/KaTeX/main/fonts/KaTeX_Size3-Regular.woff',
\      },
\      {
\        'type': 'font',
\        'path': '_/css/extra/fonts/KaTeX_Size3-Regular.woff2',
\        'url': 'https://raw.githubusercontent.com/KaTeX/KaTeX/main/fonts/KaTeX_Size3-Regular.woff2',
\      },
\      {
\        'type': 'js',
\        'path': '_/js/extra/katex.min.js',
\        'url': 'https://cdn.jsdelivr.net/npm/katex@latest/dist/katex.min.js',
\        'code': [
\          'document.querySelectorAll(''pre code.language-katex'').forEach(elem => {',
\          '  const html = katex.renderToString(elem.innerText, {',
\          '    displayMode: true,',
\          '    output: ''html'',',
\          '    throwOnError: false,',
\          '  })',
\          '  const span = document.createElement(''span'')',
\          '  span.innerHTML = html',
\          '  elem.parentNode.replaceWith(span)',
\          '})',
\          'document.querySelectorAll(''.inlkatex'').forEach(elem => {',
\          '  const html = katex.renderToString(elem.innerText, {',
\          '    output: ''html'',',
\          '    throwOnError: false,',
\          '  })',
\          '  const span = document.createElement(''span'')',
\          '  span.innerHTML = html',
\          '  elem.replaceWith(span)',
\          '})',
\        ],
\      },
\    ],
\  },
\]

```