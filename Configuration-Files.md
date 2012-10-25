JSILc allows you to control translation of your applications and libraries by providing one or more JSIL Configuration Files with the extension <tt>.jsilconfig</tt>.

## Where JSILc finds configuration files
* JSILc will automatically load any .jsilconfig files you pass it on the command line and apply them to all files translated during that session.
* JSILc will search next to each .sln file translated for a matching .jsilconfig file: <tt>Foo.sln.jsilconfig</tt>. This configuration file will affect only that solution and its outputs.
* JSILc will search next to each .exe or .dll file translated for a matching .jsilconfig file: <tt>Foo.dll.jsilconfig</tt>. This configuration file will affect that assembly and its dependencies. Note that this only works for assemblies being translated directly; you cannot set per-assembly configuration for dependencies.
* A file named <tt>defaults.jsilconfig</tt> is automatically placed in the JSILc <tt>bin</tt> folder during the compile process. This file will be automatically loaded and applied during translation unless disabled (see <tt>ApplyDefaults</tt> below).

## Configuration file format
A configuration file is a single JSON dictionary. The dictionary can contain the following setting keys:

<table>
  <tr><th>Key</th><th>Type</th><th>Default Value</th><th>Description</th></tr>
  <tr>
    <td><tt>ApplyDefaults</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If true, the default project settings will be applied from <tt>defaults.jsilconfig</tt>. Note that default project settings never override settings you have specified yourself.</td>
  </tr>

  <tr>
    <td><tt>Assemblies</tt></td>
    <td>Dictionary</td>
    <td colspan="2"><center><b>See the 'Assembly Settings' section below.</b></center></td>
  </tr>

  <tr>
    <td><tt>AutoLoadConfigFiles</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If true, JSILc will automatically search for and load .jsilconfig files next to solutions and assemblies, as described above.</td>
  </tr>

  <tr>
    <td><tt>FrameworkVersion</tt></td>
    <td>Float</td>
    <td><i>automatic</i></td>
    <td>Allows you to specify which version of the .NET framework your application uses. Currently, JSILc only supports <tt>3.5</tt> and <tt>4.0</tt>.</td>
  </tr>

  <tr>
    <td><tt>GenerateContentManifest</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If true, the <tt>.manifest.js</tt> file produced by JSIL will include a content manifest listing the paths and sizes of all the scripts and other content referenced by your project. For XNA games, this will include all your XNA assets. This manifest can be used in order to automatically load all the necessary files for your application (<tt>JSIL.Browser.js</tt> uses it automatically if present).</td>
  </tr>

  <tr>
    <td><tt>GenerateSkeletonsForStubbedAssemblies</tt></td>
    <td>Boolean</td>
    <td><tt>false</tt></td>
    <td>If true, any stubbed assemblies translated will be produced as a 'skeleton', where the class definitions are replaced with <tt>JSIL.ImplementExternals</tt> calls and each method body is replaced with a <tt>throw</tt> statement. These skeletons can easily be copy-pasted to create your own JavaScript implementation of .NET libraries.</td>
  </tr>

  <tr>
    <td><tt>IncludeDependencies</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If true, any assembly loaded for translation will be automatically scanned for dependent assemblies, and those dependent assemblies will be loaded and translated with it. This is necessary in order to produce working JavaScript, but you can disable it if you are certain that none of the dependent assemblies' types or functions are used.</td>
  </tr>

  <tr>
    <td><tt>Optimizer</tt></td>
    <td>Dictionary</td>
    <td colspan="2"><center><b>See the 'Optimizer Settings' section below.</b></center></td>
  </tr>

  <tr>
    <td><tt>OutputDirectory</tt></td>
    <td>String</td>
    <td><i>none</i></td>
    <td>Specifies the location where all output JavaScript, Manifests and log files will be placed. Supports [[Variable Expansion]].</td>
  </tr>

  <tr>
    <td><tt>Profile</tt></td>
    <td>String</td>
    <td><i>automatic</i></td>
    <td>Specifies the name of a specific Profile to use during translation.</td>
  </tr>

  <tr>
    <td><tt>ProfileSettings</tt></td>
    <td>Dictionary</td>
    <td colspan="2"><center>Specifies settings for the profile being used during translation. The default profile has no settings.</center></td>
  </tr>

  <tr>
    <td><tt>SolutionBuilder</tt></td>
    <td>Dictionary</td>
    <td colspan="2"><center><b>See the 'Solution Builder Settings' section below.</b></center></td>
  </tr>

  <tr>
    <td><tt>UseDefaultProxies</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If true, JSILc will automatically load the default proxies library for the <tt>FrameworkVersion</tt> you've specified. If false, no default proxies library will be loaded and you must specify one yourself. This is useful if you are using a custom version of mscorlib.</td>
  </tr>

  <tr>
    <td><tt>UseLocalProxies</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If true, JSILc will automatically scan each translated assembly for Proxies to apply during the translation process. If false, only Proxy libraries loaded explicitly using the Proxies setting (below, in Assembly Settings) will be used.</td>
  </tr>

  <tr>
    <td><tt>UseSymbols</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If true, JSILc will search for .pdb/.mdb symbols for each loaded assembly, and use variable names from the symbols to improve the quality of the output JavaScript.</td>
  </tr>

  <tr>
    <td><tt>UseThreads</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If true, JSILc will attempt to use multiple threads for translation. This typically provides a 25-50% speedup per-core when decompiling .NET assemblies and optimizing output JavaScript. Note, however, that this may increase memory usage or cause you to hit bugs in the compiler, so you may wish to try turning it off if you run into problems.</td>
  </tr>

  <tr>
    <td><tt>FilenameEscapeRegex</tt></td>
    <td>String</td>
    <td><tt>null</tt></td>
    <td>If specified, any characters matching this regex in output filenames will be replaced with underscores.</td>
  </tr>

</table>

## Assembly Settings
The assembly settings are stored as a nested JSON dictionary, with the following options:

<table>
  <tr><th>Key</th><th>Type</th><th>Default Value</th><th>Description</th></tr>

  <tr>
    <td><tt>Ignored</tt></td>
    <td>Array of Strings</td>
    <td><tt>[]</tt></td>
    <td>Specifies one or more <b>regular expressions</b> to apply to the filename and/or assembly name of all assemblies translated. If a match is found, that assembly is <b>completely ignored</b> during translation.</td>
  </tr>

  <tr>
    <td><tt>Proxies</tt></td>
    <td>Array of Strings</td>
    <td><tt>[]</tt></td>
    <td>Specifies the location of one or more Proxy Assemblies to apply when translating your application.</td>
  </tr>

  <tr>
    <td><tt>Stubbed</tt></td>
    <td>Array of Strings</td>
    <td><tt>[]</tt></td>
    <td>Specifies one or more <b>regular expressions</b> to apply to the filename and/or assembly name of all assemblies translated. If a match is found, code will not be generated for that assembly's methods; only type information and external method signatures will be produced.</td>
  </tr>

</table>

## Optimizer Settings
The optimizer has a number of passes with specific purposes. By default, they are all enabled, but if your application is having strange issues, disabling one of these passes may fix it. **If a problem in your application goes away when you disable any of these passes, please report an Issue!** Note that disabling an optimization pass may break some applications because certain optimizations are required for working JavaScript to be produced.
The optimizer settings are stored as a nested JSON dictionary, with the following options:

<table>
  <tr><th>Key</th><th>Type</th><th>Default Value</th><th>Description</th></tr>

  <tr>
    <td><tt>CacheMethodSignatures</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If false, disables the use of cached method signatures. Cached method signatures look like <tt>$sig.get(xxxx,</tt> and are used to speed up overloaded method calls.</td>
  </tr>

  <tr>
    <td><tt>EliminateRedundantControlFlow</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If false, disables elimination of redundant control flow. This pass is primarily responsible for eliminating <tt>break</tt>, <tt>continue</tt> and <tt>goto</tt> statements that cannot possibly be reached within a given function during normal execution.</td>
  </tr>

  <tr>
    <td><tt>EliminateStructCopies</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If false, disables the struct copy elimination pass. This pass is based on static analysis of your program and may introduce subtle errors into code that uses structs.</td>
  </tr>

  <tr>
    <td><tt>EliminateTemporaries</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If false, disables elimination of temporary variables. Temporary variable elimination is based on static analysis of your program, so bugs may cause it to eliminate variables in a way that changes the behavior of your program or makes it dramatically slower.</td>
  </tr>

  <tr>
    <td><tt>SimplifyLoops</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If false, disables the loop simplification pass. This pass attempts to convert the <tt>while</tt> loops contained in raw .NET IL back into <tt>for</tt> and <tt>do</tt> loops that better match the original C#.</td>
  </tr>

  <tr>
    <td><tt>SimplifyOperators</tt></td>
    <td>Boolean</td>
    <td><tt>true</tt></td>
    <td>If false, disables the operator simplification pass. This pass attempts to simplify redundant binary and unary expressions (for example, by turning <tt>!!!false</tt> into <tt>!false</tt>.</td>
  </tr>

</table>

## Solution Builder Settings
The solution builder is responsible for building any .sln files passed to JSILc on the command line and producing a list of the project's outputs. The solution builder settings are stored as a nested JSON dictionary, with the following options:

<table>
  <tr><th>Key</th><th>Type</th><th>Default Value</th><th>Description</th></tr>

  <tr>
    <td><tt>Configuration</tt></td>
    <td>String</td>
    <td><i>MSBuild default</i></td>
    <td>Specifies the specific configuration of your solution(s) to build.</td>
  </tr>

  <tr>
    <td><tt>Platform</tt></td>
    <td>String</td>
    <td><i>MSBuild default</i></td>
    <td>Specifies the specific platform of your solution(s) to build.</td>
  </tr>

  <tr>
    <td><tt>Target</tt></td>
    <td>String</td>
    <td><tt>Build</tt></td>
    <td>Specifies the specific target of your solution(s) to build. Meaningful choices are probably <tt>Build</tt> and <tt>Rebuild</tt></td>
  </tr>

  <tr>
    <td><tt>LogVerbosity</tt></td>
    <td>String</td>
    <td><tt>Quiet</tt></td>
    <td>Specifies the verbosity of MSBuild log messages. Adjusting this can be useful when troubleshooting problems with MSBuild. Valid options are <tt>Quiet</tt>, <tt>Minimal</tt>, <tt>Normal</tt>, <tt>Detailed</tt>, and <tt>Diagnostic</tt>.</td>
  </tr>

</table>