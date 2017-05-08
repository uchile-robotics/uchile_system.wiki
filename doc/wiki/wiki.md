# Wiki

## Original Message from Bitbucket Wiki:

This wiki uses the [Markdown](http://daringfireball.net/projects/markdown/) syntax.

The wiki itself is actually a git repository, which means you can clone it, edit it locally/offline, add images or any other file type, and push it back to us. It will be live immediately.

Go ahead and try:

```
$ git clone https://<bitbucketuser>@bitbucket.org/MauricioCorrea/bendercode.git/wiki
```

Wiki pages are normal files, with the .md extension. You can edit them locally, as well as creating new ones.

### Syntax highlighting


You can also highlight snippets of text (we use the excellent [Pygments][] library).

[Pygments]: http://www.pygments.org/

Here's an example of some Python code:

```
#!python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```


You can check out the source of this page to see how that's done, and make sure to bookmark [the vast library of Pygment lexers][lexers], we accept the 'short name' or the 'mimetype' of anything in there.
[lexers]: http://pygments.org/docs/lexers/

Have fun!

## Documentation Guidelines

rellenar

### Supported Markdown

Bitbucket Supported Markdown for READMEs, comments, and Wiki: [MarkdownDemo](https://bitbucket.org/tutorials/markdowndemo)

## Markdown Editors/Viewers

### Sublime Text 2

Obs: Se utiliza SublimeText2 por no haber testeado los plugins en las últimas versiones.

En SublimeText2 se puede formar un buen entorno de desarrollo para documentos Markdown (ver [link](http://www.macstories.net/roundups/sublime-text-2-and-markdown-tips-tricks-and-links/)). A continuación se presenta la configuración básica usada para el desarrollo de ésta wiki:

1. Instalación de SublimeText
    * [Descargue](http://www.sublimetext.com/) e instale la versión acorde a su SO 
2. **Package Control** Plugin
    * Gestor de paquetes/plugins para Sublime Text ([link](https://sublime.wbond.net/installation))
    * **OBS:** Al parecer es necesario abrir sublime en modo superuser para realizar la instalación de los plugins
3. Instalar plugins útiles usando **Package Control**
    * [Ver](https://sublime.wbond.net/docs/usage) el uso del gestor, para instalar los siguientes packages:
    1. MarkdownEditing
    2. SmartMarkdown
    3. MarkdownPreview
4. Configuración de los plugins:
    1. TODO
5. Uso:
    * Con la configuración presentada, se tendrá resaltado de sintaxis, autocompletación, ...
    * Para la visualización:
        1. `Ctrl + B`: para generar los archivos html.
        2. Utilizar algún navegador web para la visualización.


