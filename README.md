чтобы играть должен быть установлен компилятор gcc для ред ос на виндовс не обязательно, там все уже скомпилированно
должна быть установлена библиотека рэйлиб
gcc Code.c raylib_src/rcore.c raylib_src/rshapes.c raylib_src/rtextures.c raylib_src/rtext.c raylib_src/rmodels.c raylib_src/raudio.c raylib_src/utils.c raylib_src/rglfw.c -o game -Iraylib_src -Iraylib_src/external/glfw/include -DPLATFORM_DESKTOP -DGRAPHICS_API_OPENGL_33 -lGL -lm -lpthread -ldl -lrt -lX11
