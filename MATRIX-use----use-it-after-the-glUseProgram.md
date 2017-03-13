case WM_SIZE:
    	glViewport(0, 0, LOWORD(lParam), HIWORD(lParam));
    

        GLfloat vertices1[]={
						0.0f, 0.5f, 0.0f,
						0.5f, -0.5f, 0.0f,
						-0.5f, -0.5f, 0.0f
					};

					GLfloat colours[] = {
						1.0f, 0.0f, 0.0f,
						0.0f, 1.0f, 0.0f,
						0.0f, 0.0f, 1.0f
					};

GLuint vbo_v = 0;
glGenBuffers(1, &vbo_v);
glBindBuffer(GL_ARRAY_BUFFER, vbo_v);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices1), vertices1, GL_STATIC_DRAW);

GLuint vbo_c = 0;
glGenBuffers(1, &vbo_c);
glBindBuffer(GL_ARRAY_BUFFER, vbo_c);
glBufferData(GL_ARRAY_BUFFER, sizeof(colours), colours, GL_STATIC_DRAW);

glGenVertexArrays(1, &vao);
glBindVertexArray(vao);
glEnableVertexAttribArray(0);
					
glBindBuffer(GL_ARRAY_BUFFER, vbo_v);
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 0, NULL);

glEnableVertexAttribArray(1);
glBindBuffer(GL_ARRAY_BUFFER, vbo_c);
glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, 0, NULL);


GLuint vs = glCreateShader(GL_VERTEX_SHADER);
glShaderSource(vs, 1, &pVS, NULL);

glCompileShader(vs);
					
					
GLuint fs = glCreateShader(GL_FRAGMENT_SHADER);
glShaderSource(fs, 1, &pFS, NULL);

glCompileShader(fs);

ShaderProgram = glCreateProgram();


glAttachShader(ShaderProgram, fs);
glAttachShader(ShaderProgram, vs);
glLinkProgram(ShaderProgram);

break;


WM_PAINT:
	glClear(GL_COLOR_BUFFER_BIT|GL_DEPTH_BUFFER_BIT);
					 
					 
	glUseProgram(ShaderProgram);
	
//the matrix is upladed afet glUseProgram				 
	static float matrix[] = {
		1.0f, 0.0f, 0.0f, 0.0f,
		0.0f, 1.0f, 0.0f, 0.0f,
		0.0f, 0.0f, 1.0f, 0.0f,
		0.5f, 0.0f, 0.0f, 1.0f
	};

	int matrix_location = glGetUniformLocation(ShaderProgram, "matrix");

	if (matrix_location == -1)
	{
		return 0;
	}
	else
		glUniformMatrix4fv(matrix_location, 1, GL_FALSE, matrix);
					 
					 
					 
	glBindVertexArray(vao);
 

	glDrawArrays(GL_TRIANGLES, 0, 3);

	glEnd();
	glFlush();