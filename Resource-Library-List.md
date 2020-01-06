# Resource Library List

The custom resource library has many predefined resources that can be used easily in a script. It ~has~ will have them for multiple operating systems so the terminology doesn't change per OS. For example let's create a script that pulls in python, Visual Studio Code, Google Chrome, and rustlang:

```python
from pystall.core import build, show_logs
from pystall.library import python, vscode, chrome, rust

show_logs()

build(python, vscode, chrome, rust)
```

Here is a table with all the currently implemented resources:

| Common Name | Variable Name | Description | Website | Type | Windows | Mac | Linux |
|-------------|---------------|-------------|---------|------|---------|-----|-------|
| Python | python | The python programming language installer | http://python.org/ | Binary installer | ✓ | x | x |
| Golang| go | The go programming language installer | https://golang.org/ | Binary installer | ✓ | x | x |
| Visual Studio Code | vscode | Visual Studio Code editor | https://code.visualstudio.com/ | Binary installer | ✓ | x | x |
| Git | git | The git version control system installer | https://git-scm.com/ | Binary installer | ✓ | x | x |
| Open Broadcast System | obs | The open broadcast system installer | https://obsproject.com/ | Binary installer | ✓ | x | x |
| Rustlang | rust | The rust language installer | https://www.rust-lang.org/ | Binary installer | ✓ | x | x |
| Haskell | haskell | The haskell language installer | https://haskell.org/ |Binary installer | ✓ | x | x |
| Typora | typora | The typora markdown editor installer | https://www.typora.io/ | Binary installer | ✓ | x | x |
| Steam | steam | The steam game storefront installer | https://store.steampowered.com/ | Binary installer | ✓ | x | x |
| Google Chrome | chrome | The google chrome browser installer | https://www.google.com/chrome/ | Binary installer | ✓ | x | x |
| Mozilla FireFox | firefox | The mozilla FireFox browser installer | https://www.mozilla.org/en-CA/firefox/ | Binary installer | ✓ | x | x |
| Brave | brave | The brave browser installer | https://brave.com/ | Binary installer | ✓ | x | x |
| Opera | opera | The opera browser installer | https://www.opera.com/ | Binary installer | ✓ | x | x |
| Creative Cloud Desktop App | creative_cloud | The creative_cloud desktop app zip | https://www.adobe.com/ca/creativecloud.html | ZIP archive | ✓ | x | x |
| Cmder Terminal Emulator | cmder | The Cmder Terminal Emulator zip | https://cmder.net/ | ZIP archive | ✓ | x | x |
| Micro Console Emulator | micro | The micro console editor zip | https://micro-editor.github.io/ | ZIP archive | ✓ | x | x |

