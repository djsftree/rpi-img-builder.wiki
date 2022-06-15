```

Debug file information:
Note: Using POSIX realtime
2022-06-15 10:33:47.267 (   2.797s) [        AC3BD010]vtkOpenGLRenderWindow.c:517    ERR| vtkXOpenGLRenderWindow (0x55a3ed00b0): Unable to find a valid OpenGL 3.2 or later implementation. Please update your video card driver to the latest version. If you are using Mesa please make sure you have version 11.2 or later and make sure your driver in Mesa supports OpenGL 3.2 such as llvmpipe or openswr. If you are on windows and using Microsoft remote desktop note that it only supports OpenGL 3.2 with nvidia quadro cards. You can use other remoting software such as nomachine to avoid this issue.
2022-06-15 10:33:47.267 (   2.797s) [        AC3BD010]     vtkOpenGLState.cxx:1795  WARN| Hardware does not support the number of textures defined.
2022-06-15 10:33:47.267 (   2.797s) [        AC3BD010]     vtkOpenGLState.cxx:1795  WARN| Hardware does not support the number of textures defined.
2022-06-15 10:33:47.269 (   2.799s) [        AC3BD010]     vtkOpenGLState.cxx:1795  WARN| Hardware does not support the number of textures defined.
2022-06-15 10:33:47.269 (   2.799s) [        AC3BD010]     vtkOpenGLState.cxx:1795  WARN| Hardware does not support the number of textures defined.
2022-06-15 10:33:47.269 (   2.799s) [        AC3BD010]     vtkOpenGLState.cxx:1795  WARN| Hardware does not support the number of textures defined.
2022-06-15 10:33:47.270 (   2.800s) [        AC3BD010]     vtkOpenGLState.cxx:1795  WARN| Hardware does not support the number of textures defined.
2022-06-15 10:33:47.270 (   2.800s) [        AC3BD010]     vtkOpenGLState.cxx:1795  WARN| Hardware does not support the number of textures defined.
2022-06-15 10:33:47.295 (   2.825s) [        AC3BD010]   vtkShaderProgram.cxx:437    ERR| vtkShaderProgram (0x55a3d2bb00): 1: #version 150
2: #ifndef GL_ES
3: #define highp
4: #define mediump
5: #define lowp
6: #endif // GL_ES
7: #define attribute in
8: #define varying out
9: 
10: in vec4 ndCoordIn;
11: in vec2 texCoordIn;
12: out vec2 texCoord;
13: void main()
14: {
15:   gl_Position = ndCoordIn;
16:   texCoord = texCoordIn;
17:   //VTK::TCoord::Flip
18: }

2022-06-15 10:33:47.295 (   2.825s) [        AC3BD010]   vtkShaderProgram.cxx:438    ERR| vtkShaderProgram (0x55a3d2bb00): 0:1(10): error: GLSL 1.50 is not supported. Supported versions are: 1.10, 1.20, 1.00 ES, and 3.00 ES

2022-06-15 10:33:47.296 (   2.826s) [        AC3BD010]vtkOpenGLVertexArrayObj:265    ERR| vtkOpenGLVertexArrayObject (0x55a4e96230): attempt to add attribute without a program for attribute ndCoordIn
2022-06-15 10:33:47.296 (   2.826s) [        AC3BD010]vtkOpenGLQuadHelper.cxx:70    WARN| Error binding ndCoords to VAO.
2022-06-15 10:33:47.296 (   2.826s) [        AC3BD010]vtkOpenGLRenderWindow.c:1099   ERR| vtkXOpenGLRenderWindow (0x55a3ed00b0): Couldn't build the shader program for resolving msaa.
2022-06-15 10:33:47.297 (   2.827s) [        AC3BD010]   vtkShaderProgram.cxx:437    ERR| vtkShaderProgram (0x55a3c143f0): 1: #version 150
2: #ifndef GL_ES
3: #define highp
4: #define mediump
5: #define lowp
6: #endif // GL_ES
7: #define attribute in
8: #define varying out
9: 
10: in vec4 ndCoordIn;
11: in vec2 texCoordIn;
12: out vec2 texCoord;
13: void main()
14: {
15:   gl_Position = ndCoordIn;
16:   texCoord = texCoordIn;
17:   //VTK::TCoord::Flip
18: }

2022-06-15 10:33:47.297 (   2.827s) [        AC3BD010]   vtkShaderProgram.cxx:438    ERR| vtkShaderProgram (0x55a3c143f0): 0:1(10): error: GLSL 1.50 is not supported. Supported versions are: 1.10, 1.20, 1.00 ES, and 3.00 ES

2022-06-15 10:33:47.297 (   2.827s) [        AC3BD010]vtkOpenGLVertexArrayObj:265    ERR| vtkOpenGLVertexArrayObject (0x55a4e97920): attempt to add attribute without a program for attribute ndCoordIn
2022-06-15 10:33:47.297 (   2.827s) [        AC3BD010]vtkOpenGLQuadHelper.cxx:70    WARN| Error binding ndCoords to VAO.
2022-06-15 10:33:47.297 (   2.827s) [        AC3BD010]vtkOpenGLRenderWindow.c:951    ERR| vtkXOpenGLRenderWindow (0x55a3ed00b0): Couldn't build the shader program for depth blits
2022-06-15 10:33:47.443 (   2.973s) [        AC3BD010]     vtkOpenGLState.cxx:1795  WARN| Hardware does not support the number of textures defined.
2022-06-15 10:33:47.443 (   2.973s) [        AC3BD010]     vtkOpenGLState.cxx:1795  WARN| Hardware does not support the number of textures defined.
2022-06-15 10:33:47.447 (   2.977s) [        AC3BD010]     vtkOpenGLState.cxx:1795  WARN| Hardware does not support the number of textures defined.
2022-06-15 10:33:47.447 (   2.977s) [        AC3BD010]     vtkOpenGLState.cxx:1795  WARN| Hardware does not support the number of textures defined.
2022-06-15 10:33:47.447 (   2.977s) [        AC3BD010]     vtkOpenGLState.cxx:1795  WARN| Hardware does not support the number of textures defined.
2022-06-15 10:33:47.450 (   2.980s) [        AC3BD010]   vtkShaderProgram.cxx:437    ERR| vtkShaderProgram (0x55a4e9b3c0): 1: #version 150
2: #ifndef GL_ES
3: #define highp
4: #define mediump
5: #define lowp
6: #endif // GL_ES
7: #define attribute in
8: #define varying out
9: 
10: 
11: /*=========================================================================
12: 
13:   Program:   Visualization Toolkit
14:   Module:    vtkPolyDataVS.glsl
15: 
16:   Copyright (c) Ken Martin, Will Schroeder, Bill Lorensen
17:   All rights reserved.
18:   See Copyright.txt or http://www.kitware.com/Copyright.htm for details.
19: 
20:      This software is distributed WITHOUT ANY WARRANTY; without even
21:      the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR
22:      PURPOSE.  See the above copyright notice for more information.
23: 
24: =========================================================================*/
25: 
26: in vec4 vertexMC;
27: 
28: 
29: 
30: // frag position in VC
31: out vec4 vertexVCVSOutput;
32: 
33: // optional normal declaration
34: //VTK::Normal::Dec
35: 
36: // extra lighting parameters
37: //VTK::Light::Dec
38: 
39: // Texture coordinates
40: //VTK::TCoord::Dec
41: 
42: // material property values
43: //VTK::Color::Dec
44: 
45: // clipping plane vars
46: //VTK::Clip::Dec
47: 
48: // camera and actor matrix values
49: uniform mat4 MCDCMatrix;
50: uniform mat4 MCVCMatrix;
51: 
52: // Apple Bug
53: //VTK::PrimID::Dec
54: 
55: // Value raster
56: //VTK::ValuePass::Dec
57: 
58: // picking support
59: //VTK::Picking::Dec
60: 
61: void main()
62: {
63:   //VTK::CustomBegin::Impl
64: 
65:   //VTK::Color::Impl
66: 
67:   //VTK::Normal::Impl
68: 
69:   //VTK::TCoord::Impl
70: 
71:   //VTK::Clip::Impl
72: 
73:   //VTK::PrimID::Impl
74: 
75:   vertexVCVSOutput = MCVCMatrix * vertexMC;
76:   gl_Position = MCDCMatrix * vertexMC;
77: 
78: 
79:   //VTK::ValuePass::Impl
80: 
81:   //VTK::Light::Impl
82: 
83:   //VTK::Picking::Impl
84: 
85:   //VTK::CustomEnd::Impl
86: }

2022-06-15 10:33:47.450 (   2.980s) [        AC3BD010]   vtkShaderProgram.cxx:438    ERR| vtkShaderProgram (0x55a4e9b3c0): 0:1(10): error: GLSL 1.50 is not supported. Supported versions are: 1.10, 1.20, 1.00 ES, and 3.00 ES

/usr/bin/linuxcnc: line 963:  5885 Segmentation fault      $EMCDISPLAY -ini "$INIFILE" $EMCDISPLAYARGS $EXTRA_ARGS
5838
5881
Stopping realtime threads
Unloading hal components
Note: Using POSIX realtime





Traceback (most recent call last):
  File "/home/cnc/.local/bin/qtpyvcp", line 33, in <module>
    sys.exit(load_entry_point('qtpyvcp', 'console_scripts', 'qtpyvcp')())
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/app/__init__.py", line 74, in main
    run(opts, None)
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/app/__init__.py", line 102, in run
    load_vcp(opts)
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/app/launcher.py", line 131, in load_vcp
    if _load_vcp_from_entry_point(vcp, opts):
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/app/launcher.py", line 181, in _load_vcp_from_entry_point
    vcp.main(opts)
  File "/home/cnc/dev/qtpyvcp/video_tests/opengl_test/__init__.py", line 36, in main
    qtpyvcp.run_vcp(opts, VCP_CONFIG_FILE)
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/__init__.py", line 27, in run_vcp
    run(*args, **kwargs)
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/app/__init__.py", line 129, in run
    launch_application(opts, config)
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/app/launcher.py", line 78, in launch_application
    loadWindows(config['windows'])
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/app/launcher.py", line 228, in loadWindows
    window = _initialize_object_from_dict(window_dict)
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/app/launcher.py", line 208, in _initialize_object_from_dict
    return obj(*args, **kwargs)
  File "/home/cnc/dev/qtpyvcp/video_tests/opengl_test/mainwindow.py", line 10, in __init__
    super(MyMainWindow, self).__init__(*args, **kwargs)
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/widgets/form_widgets/main_window.py", line 43, in __init__
    self.loadUi(ui_file)
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/widgets/form_widgets/main_window.py", line 102, in loadUi
    uic.loadUi(ui_file, self)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/__init__.py", line 238, in loadUi
    return DynamicUILoader(package).loadUi(uifile, baseinstance, resource_suffix)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/Loader/loader.py", line 66, in loadUi
    return self.parse(filename, resource_suffix)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 1037, in parse
    actor(elem)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 828, in createUserInterface
    self.traverseWidgetTree(elem)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 806, in traverseWidgetTree
    handler(self, child)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 273, in createWidget
    self.traverseWidgetTree(elem)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 806, in traverseWidgetTree
    handler(self, child)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 503, in createLayout
    self.traverseWidgetTree(elem)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 806, in traverseWidgetTree
    handler(self, child)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 546, in handleItem
    self.traverseWidgetTree(elem)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 806, in traverseWidgetTree
    handler(self, child)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 273, in createWidget
    self.traverseWidgetTree(elem)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 806, in traverseWidgetTree
    handler(self, child)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 503, in createLayout
    self.traverseWidgetTree(elem)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 806, in traverseWidgetTree
    handler(self, child)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 546, in handleItem
    self.traverseWidgetTree(elem)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 806, in traverseWidgetTree
    handler(self, child)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 264, in createWidget
    self.stack.push(self.setupObject(widget_class, parent, elem))
  File "/usr/lib/python3/dist-packages/PyQt5/uic/uiparser.py", line 228, in setupObject
    obj = self.factory.createQObject(clsname, name, args, is_attribute)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/objcreator.py", line 100, in createQObject
    factory = self.findQObjectType(classname)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/objcreator.py", line 125, in findQObjectType
    w = module.search(classname)
  File "/usr/lib/python3/dist-packages/PyQt5/uic/Loader/qobjectcreator.py", line 113, in search
    module = __import__(mname, {}, {}, (cls,))
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/widgets/display_widgets/gcode_backplot/__init__.py", line 1, in <module>
    from .gcode_backplot import GcodeBackplot
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/widgets/display_widgets/gcode_backplot/gcode_backplot.py", line 30, in <module>
    from qtpyvcp.widgets.display_widgets.gcode_backplot.qbackplot import QBackPlot
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/widgets/display_widgets/gcode_backplot/qbackplot.py", line 53, in <module>
    from qtpyvcp.widgets.display_widgets.gcode_backplot import glcanon, glnav
  File "/home/cnc/dev/qtpyvcp/qtpyvcp/widgets/display_widgets/gcode_backplot/glcanon.py", line 19, in <module>
    from minigl import *
ModuleNotFoundError: No module named 'minigl'


apt install -y meson mako

wget https://archive.mesa3d.org/mesa-22.1.1.tar.xz
tar -xvf mesa-22.1.1.tar.xz
mkdir -p mesa-22.1.1/build
cd mesa-22.1.1/build

meson                          \
  ..                           \
  --buildtype=release          \
  -Dvulkan-drivers=            \
  -Ddri-drivers=               \
  -Dgallium-vdpau=disabled     \
  -Dgallium-xvmc=disabled      \
  -Dgallium-omx=disabled       \
  -Dgallium-va=disabled        \
  -Dgallium-xa=disabled        \
  -Dgallium-nine=false         \
  -Dgallium-opencl=disabled    \
  -Dbuild-tests=false          \
  -Degl=disabled               \
  -Dgbm=disabled               \
  -Dglx=gallium-xlib           \
  -Dplatforms=x11              \
  -Dglvnd=false                \
  -Dosmesa=true                \
  -Dopengl=true                \
  -Dgles1=disabled             \
  -Dgles2=disabled             \
  -Dshared-glapi=enabled       \
  -Dllvm=enabled               \
  -Dshared-llvm=enabled        \
  -Dgallium-drivers=swrast

ninja
ninja install


```