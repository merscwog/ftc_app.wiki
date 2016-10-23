# ftc_app external code and module inclusion

## Multiple custom sources in one external directory added as new FTC-Team-25 sub project
<pre>
some-ftc-directory/
|_ ftc_app/
|_ FTC-Team-25/
   |_ ftc-module.gradle
   |_ java/
   |  |_ ...
   |_ 2016/
      |_ ...
</pre>

### FTC-Team-25/ftc-module.gradle
<pre lang="groovy">
ftc {
  type = 'injected'
  srcDirs = 'java, 2016'
}
</pre>

## Alternative multiple custom sources in external directory added as FTC-Team-25 sub project
<pre>
some-ftc-directory/
|_ ftc_app/
|_ FTC-Team-25/
   |_ build.gradle
   |_ ftc-module.gradle
   |_ java/
   |  |_ ...
   |_ 2016/
      |_ ...
</pre>

### FTC-Team-25/ftc-module.gradle
<pre lang="groovy">
ftc.type = 'injected'
</pre>

### FTC-Team-25/build.gradle
<pre lang="groovy">
android.sourceSets.main.java.srcDirs('java', '2016')
</pre>

## Standard src/main/java layout in injected module and standalone library added as team519 and ftc-utilities sub projects
<pre>
some-ftc-directory/
|_ ftc_app/
|_ ftc-utilities/
|  |_ build.gradle
|  |_ ftc-module.gradle
|  |_ src/
|     |_ main/
|        |_ java/
|           |_ ...
|
|_ team519/
   |_ build.gradle
   |_ ftc-module.gradle
   |_ src/
      |_ main/
         |_ java/
            |_ ...
</pre>

### ftc-utilities/ftc-module.gradle
<pre lang="groovy">
// ftc.type = 'external'
// Double slashes are comments, so this is logically an empty file
//
// Full defaults are:
// ftc {
//   type = 'external'
// }
//
// Maximum configuration:
// ftc {
//   type = 'injected'
//   name = 'customProjectName'
//   enabled = true
//   srcDirs = 'java, src/java, ftc/java'
// }
</pre>

### ftc-utilities/build.gradle
<pre lang="groovy">
apply plugin: 'com.android.library'
   ... more stuff ...
}
</pre>

### team519/ftc-module.gradle
<pre lang="groovy">
ftc.type = 'injected'
</pre>

### team519/build.gradle
<pre lang="groovy">
dependencies {
    compile project(':ftc-utilities')
}
</pre>

## (NOT RECOMMENDED) Multiple custom sources in one external directory added as sourceSets to TeamCode sub project
<pre>
some-ftc-directory/
|_ ftc_app/
|_ FTC-Team-25/
   |_ ftc-module.gradle
   |_ java/
   |  |_ ...
   |_ 2016/
      |_ ...
</pre>

### FTC-Team-25/ftc-module.gradle
<pre lang="groovy">
ftc {
  type = 'source'
  srcDirs = 'java, 2016'
}
</pre>