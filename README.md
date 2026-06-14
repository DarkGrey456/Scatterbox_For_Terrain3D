Scatterbox didn't work with Terrain3D with dynamic editor collision enabled. This code does a raycast to determine the height
of the Terrain3D in the editor and runs the scatterbox that way. 
This only works for scene scattering, if you want to scatter .res objects you will have to modify the code. See 
The ScatterScene3D.gd for the raycast function.
I have only added the contents of the Scatterbox Folder in the
the addons directory - users would have to make thier own directory in addons , e.g. res://addons/scatterbox/
and paste the contents in there.

original source:
https://github.com/The-Vector/scatterBox

<img width="1919" height="1036" alt="Screenshot 2026-06-14 171327" src="https://github.com/user-attachments/assets/31b68a12-ecb6-47ae-8feb-06c5998ef56b" />


license:

MIT License

Copyright (c) 2023 The_Vecter, 2026 Pizza_Delivery_Man

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
