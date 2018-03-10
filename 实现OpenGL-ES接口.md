在Android平台上实现OpenGL的view很简单,只需要用到GLSurfaceView和GLSurfaceView.Renderer。

`public interface Renderer {`

        `void onSurfaceCreated(GL10 gl, EGLConfig config);`

        `void onSurfaceChanged(GL10 gl, int width, int height);`

        `void onDrawFrame(GL10 gl);`
    `......`
    `} ` 

 提供了三个方法:
 - onSurfaceCreated  -------- 在Surface创建的时候调用
 - onSurfaceChanged--------   在Surface改变的的时候调用
 - onDrawFrame  ------------- 在Surface上绘制的时候调用

## 搭建一个最基本的框架 

    新建一个Android项目
    新建GLSurfaceView实例
    创建渲染器Renderer实例
    给GLSurfaceView设置Renderer实例
    显示GLSurfaceView

代码：

            `//新建GLSurfaceView实例`
            `glSurfaceView = new GLSurfaceView(this);`

            `// 创建渲染器实例`
            `MyRenderer mRenderer = new MyRenderer();`

            `// 设置渲染器`
            `glSurfaceView.setRenderer(mRenderer);`

            `//显示SurfaceView`
            `setContentView(glSurfaceView);`


        public class MyRenderer implements GLSurfaceView.Renderer {

        // Surface创建的时候调用
        @Override
        public void onSurfaceCreated(GL10 gl, EGLConfig config) {
            // 设置清屏颜色
            gl.glClearColor(0f, 1f, 0f, 0f);

        }

        // Surface改变的的时候调用
        @Override
        public void onSurfaceChanged(GL10 gl, int width, int height) {
            // 设置窗口大小
            gl.glViewport(width / 4, width / 2, width / 2, height / 2);
        }

        // 在Surface上绘制的时候调用
        @Override
        public void onDrawFrame(GL10 gl) {
            //设置渲染模式                        
            glSurfaceView. setRenderMode(GLSurfaceView.RENDERMODE_WHEN_DIRTY);

            // 清除屏幕 
            gl.glClear(GL10.GL_COLOR_BUFFER_BIT);            
        }
    }