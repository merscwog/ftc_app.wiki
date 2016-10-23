# ftc_app external code and module inclusion

## Multiple custom sources in one external directory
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

|
|_ team2-directory/
   |_ build.gradle
   |_ ftc-module.gradle
</pre>

## Alternative multiple custom sources in external directory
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
