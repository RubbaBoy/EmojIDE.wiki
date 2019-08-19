This is the EmojIDE wiki. If you would like the Javadocs, check out [this](https://docs.xn--is8hfy.ws). Here you will find out how to set up the IDE, how it works specifically, and different internal components you can use, and how to expand upon it. Check the sidebar for any links not below.

Here's a screenshot of the IDE with the IntelliJ theme, and then the Default theme in the default welcome tab:

[![IntelliJ Theme Welcome](screenshots/intellij_welcome.png)](screenshots/intellij_welcome.png)

[![IntelliJ Theme Welcome](screenshots/default_welcome.png)](screenshots/default_welcome.png)

The following are the features of the IDE, with links to pages about each one:

- 2050+ emojis across 42 Discord servers (<small>see [Emoji Distribution](Emoji-Distribution)</small>)
  - Including 2 fonts (With expandability) in 8 color variations each
  - Easy inspectability, bulk deletion, and other means of management of emojis
- Never-before-seen I/O, allowing for: (<small>see [Emoji IO](Emoji-IO)</small>)
  - No reactions for any primary Emoji I/O
  - A full ANSI keyboard in emojis, with < 1s response time (Not including render engine throttles) (<small>see [Emoji Keyboard](Emoji-IO#keyboard)</small>)
  - Help menus/embeds navigable via clicking on options
  - Selectable elements of an enum/list via emojis for settings (<small>see [Enum List](Enum-List)</small>)
  - High expandability
- A highly advanced Emoji based rendering framework (<small>see [Render Engine](Render-Engine)</small>)
  - Highly expandable with little effort
  - Advanced theming capabilities (<small>see [Theming](Theming)</small>)
    - Current themes are EmojIDE and IntelliJ
  - A render engine to handle Discord API interactions
  - 3 Displayer implementations, allowing for: (<small>see [Displayers](Render-Engine#displayers)</small>)
    - Normal emoji rendering in a channel
    - Rendering immediately to an image (As rapid development can be bottlenecked by Discord's rate limiting)
    - Rendering to a local Discord clone for an exact preview immediately
- Advanced, custom command framework
- Custom event framework
- HSQLDB Integration to store code files
- Execution and full syntax highlighting of JavaScript (<small>see [Emoji Distribution](Emoji-Distribution)</small>)