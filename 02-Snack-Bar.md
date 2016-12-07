## Like a Toast, this is a funky toast! 

Read guidelines for this component [here](https://material.google.com/components/snackbars-toasts.html).

Notify the user of any update made such as removing an item. The message can also come with an optional button such as "undo". Also you can include an icon even though is not recommend by Material Design guidelines. One this is for sure a SnackBar should not overlap a Floating Action Button.

Snap SnackBar, we are overlapping FAB!

SnackBar checks if the layout of the view is CoordinatorLayout in order to snap to the bottom and keep its content visible at the top. Otherwise; it simply figures out the root layout is a Framelayout and attaches itself right on top level, as it is part of a stack while keeping its gravity at the bottom. Next step is then change to CoordinatorLayout instead of FrameLayout for activity_main.xml

With SnackBar we are also allowing for an optional link button, and the code below shows we can handle such action.
`
Snackbar snackbarWithOption = Snackbar.make( v, "Hello from SnackBar maker!", Snackbar.LENGTH_LONG );
         snackbarWithOption.show(); 
         
         snackbarWithOption.setAction("RETRY", view -> {
            Snackbar.make( view, "File loaded!", Snackbar.LENGTH_LONG).show();
         });`

There is more room on MainActivity.java in regards to customize a snackbar by applying different colors to background, text color, and action text color!