The previous edit window was a simple text box, which did nothing to help edit the json. This has been replaced with the  [Easy Scintilla](https://github.com/adam8797/EasyScintilla) component. This gives us a simple to use 'proper' editor:

![image](https://user-images.githubusercontent.com/21052696/29749065-ea4f782c-8b1b-11e7-8923-698875bd54fb.png)

The editor window (1) provides simple syntax highlighting and supports using the tab key for indenting text. On the left we have line numbers (2) which help with locating any errors that the json validator displays. The editor supports collapsing (3) of the text to reduce what is on screen.

Matching braces (4) are highlighted when you move your cursor to the opening or closing brace. Finally, the current cursor position(5) is displayed under the edit window which, again, is useful if an error has been indicated by the json validator (_Alt+V_).

**Note** This change introduces a new package to the UI project. If the code does not immediately compile, it means that Visual Studio has not detected the package change. You will need to manually update. Open the solution in Visual Studio, right click on the _solution_ and select the _Restore NuGet Packages_ option.