## I wish I could do this using customized views!

TextInputLayout wraps EditText. Based on EditText's hint, TextInputLayout displays a label which bubbles up once the user edits the text field. On TextInputLayout we can specify if we validate or not the EditText. We can also display an error message. 
 
    <android.support.design.widget.TextInputLayout
        android:id="@+id/inputLayoutUsername"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <EditText
            android:id="@+id/etUsername"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="@string/username_hint"/>
    </android.support.design.widget.TextInputLayout>

Because I used [Android Annotations](http://androidannotations.org/), I am finding it a lot easier to write the code for these demos which were originally written in Pluralsight's [Material Design Support Library](https://app.pluralsight.com/library/courses/android-material-design-design-support-library).