The JSIL script loader (contained in <tt>JSIL.js</tt>) is responsible for loading the scripts necessary to run a JSIL game or application. The script loader (and other parts of JSIL) read configuration settings from a global variable named <tt>jsilConfig</tt>.

## jsilConfig format
The jsilConfig object is a JSON-style dictionary. The following keys can be provided:

<table>
  <tr><th>Key</th><th>Type</th><th>Default Value</th><th>Description</th></tr>
  <tr>
    <td><tt>manifests</tt></td>
    <td>Array</td>
    <td><tt>[]</tt></td>
    <td>A list of manifests to load. You typically want to include the name of your application in this list (<tt>"Foo.exe"</tt>) along with any other assemblies or content projects you want to load (<tt>"Content</tt>/<tt>FooContent.contentproj"</tt>).</td>
  </tr>

  <tr><th colspan="4">Search Paths</th></tr>
  <tr><th>Key</th><th>Type</th><th>Default Value</th><th>Description</th></tr>
  <tr>
    <td><tt>libraryRoot</tt></td>
    <td>String</td>
    <td><tt>"../Libraries/"</tt></td>
    <td>Where JSIL looks for libraries (like <tt>JSIL.Bootstrap</tt>).</td>
  </tr>
  <tr>
    <td><tt>manifestRoot</tt></td>
    <td>String</td>
    <td><tt>""</tt></td>
    <td>Where JSIL looks for manifests (like <tt>MyApp.manifest.js</tt>).</td>
  </tr>
  <tr>
    <td><tt>scriptRoot</tt></td>
    <td>String</td>
    <td><tt>""</tt></td>
    <td>Where JSIL looks for application scripts.</td>
  </tr>
  <tr>
    <td><tt>fileRoot</tt></td>
    <td>String</td>
    <td><tt>""</tt></td>
    <td>Where JSIL looks for raw files included with your application.</td>
  </tr>
  <tr>
    <td><tt>assetRoot</tt></td>
    <td>String</td>
    <td><tt>""</tt></td>
    <td></td>
  </tr>
  <tr>
    <td><tt>contentRoot</tt></td>
    <td>String</td>
    <td><tt>"Content/"</tt></td>
    <td>Where JSIL looks for XNA content (<tt>.xnb</tt> files and the like)</td>
  </tr>
  <tr>
    <td><tt>fileVirtualRoot</tt></td>
    <td>String</td>
    <td><tt>fileRoot</tt><i> or </i><tt>""</tt></td>
    <td>If <tt>readOnlyStorage</tt> is enabled, this controls the root directory where all your files are available. You may need to fiddle with this to reproduce the way your application is normally laid out on disk.</td>
  </tr>

  <tr><th colspan="4">Default UI</th></tr>
  <tr><th>Key</th><th>Type</th><th>Default Value</th><th>Description</th></tr>
  <tr>
    <td><tt>showProgressBar</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, shows a basic progress bar while loading.</td>
  </tr>
  <tr>
    <td><tt>showFullscreenButton</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, shows a button to allow the user to enter HTML5 Full Screen mode, if available.</td>
  </tr>
  <tr>
    <td><tt>showStats</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, shows basic performance statistics in an element with <tt>id="stats"</tt>.</td>
  </tr>
  <tr>
    <td><tt>graphicalStats</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, replaces the textual stats display with a simplified graphical display.</td>
  </tr>

  <tr><th colspan="4">Optional Features</th></tr>
  <tr><th>Key</th><th>Type</th><th>Default Value</th><th>Description</th></tr>
  <tr>
    <td><tt>CORS</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, turns on required support for Cross Origin Resource Sharing. You will need this to load assets (like images or sounds) from a server different than the one hosting your game. Note that many browsers still do not support this.</td>
  </tr>
  <tr>
    <td><tt>printStackTrace</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, printStackTrace.js will be loaded to provide more detailed stack traces for errors in your application. This can be useful for debugging but comes with a performance penalty.</td>
  </tr>
  <tr>
    <td><tt>webgl2d</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, webgl-2d will be loaded and used if available to accelerate graphics rendering (instead of HTML5 Canvas). WebGL-2D provides superior performance for games that use lots of color multiplication.</td>
  </tr>
  <tr>
    <td><tt>xml</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>Enables partial System.Xml support.</td>
  </tr>
  <tr>
    <td><tt>gamepad</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, gamepad.js will be loaded to provide support for XBox 360 controllers in compatible browsers on compatible PCs.</td>
  </tr>
  <tr>
    <td><tt>winForms</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, the JSIL support libraries for System.Windows.Forms and System.Drawing will be loaded.</td>
  </tr>
  <tr>
    <td><tt>xna</tt></td>
    <td>Integer</td>
    <td><tt></tt></td>
    <td>If an XNA version is specified, JSIL support libraries for that version of XNA will be loaded. Supported versions are <tt>3</tt> and <tt>4</tt>.</td>
  </tr>
  <tr>
    <td><tt>readOnlyStorage</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, the JSIL support libraries for read-only filesystem emulation will be loaded. Read-only filesystem emulation exposes all your application's files in a virtual filesystem that you can access with the standard .NET File APIs.</td>
  </tr>
  <tr>
    <td><tt>localStorage</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, the JSIL support libraries for localStorage filesystem emulation will be loaded. localStorage filesystem emulation provides a writable filesystem that you can access with the standard .NET File APIs that is automatically saved by the user's browser in localStorage. The XNA <tt>StorageDevice</tt>/<tt>StorageContainer</tt> APIs will also utilize this to save games.</td>
  </tr>
  <tr>
    <td><tt>interpreter</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, the JSIL support libraries for LINQ Expressions interpretation will be loaded (about 2Mb). It will provide support for LambdaExpression and Expression<Delegate> Compile method, but will work only if System.Colocal assembly was translated with BCL proxies.</td>
  </tr>
</table>

<table>
  <tr><th colspan="3">Extension Hooks</th></tr>
  <tr><th>Key</th><th>Arguments</th><th>Description</th></tr>
  <tr>
    <td><tt>getScreenDimensions</tt></td>
    <td><tt>void</tt></td>
    <td>If provided, this function should return an array containing the width and height of the screen. This allows you to control the screen dimensions seen by consumers of the Windows Forms and XNA APIs.</td>
  </tr>
  <tr>
    <td><tt>reportFps</tt></td>
    <td><tt>drawsPerSecond, updatesPerSecond, cacheSize, isWebGL</tt></td>
    <td>If provided, this function is called once per second with information on the current performance of the running game.</td>
  </tr>
  <tr>
    <td><tt>updateProgressBar</tt></td>
    <td><tt>prefix, suffix, bytesLoaded, bytesTotal</tt></td>
    <td>If provided, this function is called to update the loading progress bar. Prefix and suffix are strings that provide more information on the state of the loading process. bytesLoaded and bytesTotal represent the progress of the load. Note that loads currently have multiple stages so you will see progress go from 0 to 100% at least twice.</td>
  </tr>
  <tr>
    <td><tt>onLoadFailure</tt></td>
    <td><tt>path, errorText</tt></td>
    <td>If provided, this function is called once each time a file fails to load.</td>
  </tr>
  <tr>
    <td><tt>onLoadFailed</tt></td>
    <td><tt>loadFailures</tt></td>
    <td>If provided, this function is called once at the end of the loading process if any part of the load failed. The loadFailures argument is an array containing information on all of the failures. You can use this callback to present simple information to the user informing them that the load failed and suggesting solutions.</td>
  </tr>

</table>