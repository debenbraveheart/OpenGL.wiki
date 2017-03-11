
for visual studio
#include <gl\GL.h>
#include <gl\GLU.h>
#include <GL\glew.h>

#pragma comment(lib, "opengl32.lib" )
#pragma comment(lib, "glew32.lib" )
#pragma comment(lib, "glew32s.lib" )


------------------------------------------------ Init ----------------------------------------
   PIXELFORMATDESCRIPTOR pfd;
   HDC  hDC = GetDC(hWnd);
   int         pf;

   memset(&pfd, 0, sizeof(pfd));
   pfd.nSize = sizeof(pfd);
   pfd.nVersion = 1;
   pfd.dwFlags = PFD_DRAW_TO_WINDOW | PFD_SUPPORT_OPENGL;
   pfd.iPixelType = PFD_TYPE_RGBA;
   pfd.cColorBits = 32;

   pf = ChoosePixelFormat(hDC, &pfd);

   if (pf == 0) {
	   MessageBoxA(NULL, "ChoosePixelFormat() failed:  "
		   "Cannot find a suitable pixel format.", "Error", MB_OK);
	   return 0;
   }

   if (SetPixelFormat(hDC, pf, &pfd) == FALSE) {
	   MessageBoxA(NULL, "SetPixelFormat() failed:  "
		   "Cannot set format specified.", "Error", MB_OK);
	   return 0;
   }

   DescribePixelFormat(hDC, pf, sizeof(PIXELFORMATDESCRIPTOR), &pfd);


   HGLRC hRC;				/* opengl context */
   hRC = wglCreateContext(hDC);
   wglMakeCurrent(hDC, hRC);
   ReleaseDC(hWnd, hDC);

   GLenum res = glewInit();
   if (res != GLEW_OK)
   {
	   char buf[200];
	   sprintf_s(buf, "Error: '%s'\n", glewGetErrorString(res));
	   OutputDebugStringA(buf);
	   return 1;
   }
------------------------------ Release ---------------------

    wglMakeCurrent(NULL, NULL);
    ReleaseDC(hDC, hWnd);
    wglDeleteContext(hRC);



---------------------------------------------------------------------------
    hDC = GetDC(hWnd);
    hRC = wglCreateContext(hDC);
    wglMakeCurrent(hDC, hRC);

    ShowWindow(hWnd, nCmdShow);

    while(GetMessage(&msg, hWnd, 0, 0)) {
	TranslateMessage(&msg);
	DispatchMessage(&msg);
    }

    wglMakeCurrent(NULL, NULL);
    ReleaseDC(hDC, hWnd);
    wglDeleteContext(hRC);
    DestroyWindow(hWnd);