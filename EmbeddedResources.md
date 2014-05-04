The `resources` [[source set|SourceSet]] is special because it can have a _sub-source-set_ which is processed differently than the main [[source set|SourceSet]].

## Embedded resources
By default every file under the `resources` [[source set|SourceSet]] will become an _embedded resource_, with a name generated from the project's _root namespace_ and the file's _relative path_ within the [[source set|SourceSet]].

For example if the project's root namespace is `Module.Test1` and the file is located at

    src/Module/Test1/resources/Images/test.png

then the resource can be read as

```CSharp
var bmp = new Bitmap(
    assembly.GetManifestResourceStream("Module.Test1.Images.test.png");
```

## WPF resources
Files under the `wpf` subdirectory of the `resources` [[source set|SourceSet]] are added as WPF [resources files](http://msdn.microsoft.com/en-us/library/aa970494(v=vs.110).aspx#Resource_Files) instead of embedded resources.

Their name is also generated differently, instead of using `.` as separator, they get `/`. For example the WPF equivalent of the above example would be:

   src/Module/Test1/resources/wpf/Images/test.png

and then it can be accessed as

```CSharp
var imageUri = new Uri(
    "pack://application:,,,/Test1;component/Images/test.png", 
    UriKind.Absolute);

var bmp = new BitmapImage();
bmp.BeginInit();
bmp.UriSource = imageUri;
bmp.EndInit();
```