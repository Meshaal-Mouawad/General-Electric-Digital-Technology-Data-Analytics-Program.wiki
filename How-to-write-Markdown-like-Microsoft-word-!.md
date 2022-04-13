<img src="https://user-images.githubusercontent.com/72484101/163253522-30f663d5-34b1-4bea-9914-aad7b09b4c74.png" width="auto" height="auto" />

# **Markdown with PyCharm** 

PyCharm allows you to create Markdown files and view it interactively. By default, PyCharm read any file with the `.md` or `.markdown` format files

## How To Set Up Frameworks Of Markdown in PyCharm
<img src="https://user-images.githubusercontent.com/72484101/163272589-abd7a95c-08a5-46da-afa0-8bf319a90175.png" width="100" height="100" />

![image](https://user-images.githubusercontent.com/72484101/163268375-a3183892-f789-4a62-af64-44ad2461eeaf.png)

**Required plugin** Markdown (bundled)

To setup Markdown in your PyCharm Frameworks: Settings > Languages & Frameworks > Markdown.

if you see Markdown already in the list then you should be OK, otherwise make sure to check the **Filename patterns:** .md and .markdown

![image](https://user-images.githubusercontent.com/72484101/163260016-cc5cf3c1-517c-4423-8392-5ceabad2ce1f.png)

## Create a new Markdown file﻿

1. Form the menu in PyCharm Go to **File > Sittings** then follow the figure below: 
![image](https://user-images.githubusercontent.com/72484101/163255692-a1913ea4-141d-4e6d-bcc8-e58d7555a505.png)

2. Enter a name for your file with a recognized extension, for example: practice.md.

The Markdown editor provides several basic formatting actions in the floating toolbar that appears when you select a text fragment. You can use the preview pane to see the rendered HTML. 

There is also completion for links to files in the current project, for example, if you need to reference source code, images, or other Markdown files.[1]

## Code blocks﻿
if you want to type programming code and show it as code to readers use triple backticks (```) before and after the code.

**For Example:**

![image](https://user-images.githubusercontent.com/72484101/163262385-52d57d80-812d-4382-9b65-51504ba66e8d.png)

**Remember** (''') is NOT same as (```)

If you want to write in specific programming language type the name of the language after the triple backticks, it will make Markdown editor injects the corresponding language automatically. It will enable syntax highlighting and other coding assistance features for language you have specified such as: completion, inspections, and intention actions.

![image](https://user-images.githubusercontent.com/72484101/163262177-ec2b9473-12e6-41cb-905d-8ccdbc946f97.png)

**You can use the `doctest` injection to demonstrate execution of Python code in REPL mode**

![image](https://user-images.githubusercontent.com/72484101/163265441-f0cfdfbd-9d92-4e48-8d34-fbf7a9fa2492.png)

# Diagrams﻿

The Markdown editor can create diagrams supported with Mermaid and PlantUML. 

**In order to enable it Diagrams in PyCharm, follow the instructions below**

![image](https://user-images.githubusercontent.com/72484101/163267349-29e393f0-1fc9-4f07-b660-9b8823605c9a.png)

## Enable diagram support﻿
1. Press Ctrl+Alt+S to open the IDE settings and select **Languages & Frameworks | Markdown**.

2. Enable either Mermaid or PlantUML under Markdown extensions.

3. After PyCharm downloads the relevant extensions, click **OK **to apply the changes.

![image](https://user-images.githubusercontent.com/72484101/163255065-dd69e98c-861f-459d-a0bc-3232f6b8d062.png)

## HTML preview﻿
In PyCharm, the Markdown editor shows a preview pane next to it for rendered HTML code based on the Markdown file. 

You can use The Show Editor Only button or The Show Preview Only button in the top right corner of the Markdown editor to show only the editor or the preview pane.

To make Mermaid diagram in PyCharm with Markdown add `Mermaid `

![image](https://user-images.githubusercontent.com/72484101/163267119-c8af306c-dbba-4465-8f8c-c4ec057530d7.png)


***

# Markdown Syntax

![image](https://user-images.githubusercontent.com/72484101/163270676-dfbfd50a-ee7c-42f1-8e3f-57bd642e42ba.png)

> Markdown is a way to style text on 
> the web. You control the display of 
> the document; formaing words as 
> bold or italic, adding images, and 
> creating lists are just a few of the 
> things we can do with Markdown. 
> Mostly, Markdown is just regular text 
> with a few non-alphabetic characters 
> thrown in, like # or *.

**Sheet Cheat for Markdown coding** 
[Download it from here](https://enterprise.github.com/downloads/en/markdown-cheatsheet.pdf)

***
# Download PyCharm
https://www.jetbrains.com/pycharm/download/#section=windows

[<img alt="alt_text" width="40px" src="https://user-images.githubusercontent.com/72484101/163274605-3f6bfe90-3720-4f27-9b42-da5efdd86ed2.png" />](https://www.jetbrains.com/pycharm/download/#section=windows/)
![image]()


# References 
[1] This is how to create Markdown .md files in PyCharm by [clicking here]
 (https://www.jetbrains.com/help/pycharm/markdown.html#diagrams)