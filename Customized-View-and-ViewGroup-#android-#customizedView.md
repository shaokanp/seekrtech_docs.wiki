## [Android] Customized View and ViewGroup
The view in Android is only a basic UI component. It cannot be a container to add any subview as its child.
In android, if you want to manage some UI components in one class, you should use the ViewGroup.
ViewGroup is the basic container android provided and there are others container provided by android, such as FrameLayout, LinearLayout, etc.
We will introduce how to customize a view and viewgroup in the folloing part.

- **Customized View**

  1. You can create a class extends the View as its super class.
    ```java
    public MyView extends View {

    }
    ```
  2. Then, you must implement the necessary constructor and methods.

    ```java
    public MyView extends View {
      /** If you do not use this view in the xml file, this construcor is enough. **/
      public MyView(Context context){
        super(context);
      }
      @optional
       /** If you want use it in the xml file, you must declare this constructor. **/
      public MyView(Context context, AttributeSet attributeSet){
        super(context, attributeSet);
      }
      /** To measure(setup exactly) the view size, you must override this method to handle it. **/
      @Override
      protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
        int height = MeasureSpec.getSize(heightMeasureSpec);
        int width = MeasureSpec.getSize(widthMeasureSpec);
        setMeasuredDimension(width, height);
      }
      /** Draw the graph in this method. **/
      @Override
      protected void onDraw(Canvas canvas) {
        // Draw any graph you want here.
        super.onDraw(canvas);
      }
    }
    ```
    > Note: If you want refresh(redraw) a view, please call `invalidate()`
    >> **_Important: You must be careful to prevent the recursive redraw when you call `invalidate()`_**

- **Customized ViewGroup**

  There are two different ways to customize ViewGroup: **initialize with layout** or **initialize programmatically**.
  The first way is very easy to construct (write the xml code and you even are able to see the preview), but it cannot easy to control the child compoennts' position precisely. And the second way is in contrast with the first way. It is easy to control the child components' position, but you have to add all of children programmatically by yourself. Please choose the better way depending on your use case.

  - **Initailize with layout**
    1. You can create your own layout file in the /layout resources directory.
    2. Add the following class extends any Layout, inflate your layout file and add it as your child.

      ```java
      public class MyViewGroup extends LinearLayout {
        public MyViewGroup(Context context){
          ...
          LayoutInflater inflater = (LayoutInflater)context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
          addView(inflater.inflate(R.layout.layout_myviewgroup, null));
        }      
      }
      ```

  - **Initialize programmatically**
    1. Create your own class extends ViewGroup:
      ```java
      public class MyViewGroup extends ViewGroup {

      }
      ```
    2. Add the necessary constructor and methods:

      ```java
      public class MyViewGroup extends ViewGroup {
        /** constructor **/
        public MyViewGroup(Context context, AttributeSet attributeSet){
          super(context, attributeSet);
        }
        /** measure method **/
        @Override
        protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
          /** this method measure child by default **/
          measureChildren(widthMeasureSpec, heightMeasureSpec);
          /** you can define frame szie for each child **/
          for(int i = 0; i < getChildCount(); i++){
            View child = getChildAt(i);
          }
        }
        /** you can setup the position and render size for each child **/
        @Override
        protected void onLayout(boolean changed, int l, int t, int r, int b) {
          for(int i = 0; i < getChildCount(); i++){
              View child = getChildAt(i);
              child.layout(l, t, r, b);
          }
        }
      }
      ```

    > Note: if you want refresh(redraw) a viewgroup, please call `requestLayout()`
      >> **_Important: You must be careful to prevent the recursive redraw when you call `requestLayout()`_**
  - **Finally, you can use your View/ViewGroup in xml file or programmatically.**
    - In xml file:
      ```java
      <package_name.MyViewGroup
        android:id="@+id/MyViewGroup"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:gravity="center">

        <!-- you even are able to add subview here -->

        </package_name.MyViewGroup>
      ```
    - Programmatically:

      ```java
      MyViewGroup myViewGroup = new MyViewGroup(context, attributeSet);
      parent.addView(myViewGroup);
      ```

###Resources 
[Creating a View Class](https://developer.android.com/training/custom-views/create-view.html)  
[Custom Drawing](https://developer.android.com/training/custom-views/custom-drawing.html)  
[ViewGroup Developer Guides](https://developer.android.com/reference/android/view/ViewGroup.html)  
[Creating custom and compound views in Android - Tutorial](http://www.vogella.com/tutorials/AndroidCustomViews/article.html)  