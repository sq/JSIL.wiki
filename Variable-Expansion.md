Paths specified in JSILc configuration files are allowed to contain expansion variables. Expansion variables can either be standard environment variables, variables defined by JSILc, or custom variables you defined in your configuration.

## Built-in variables

Please note that some of these variables are not always available. If you attempt to use them when they are not available, JSILc will abort with an error message.

<table>
  <tr><th>Variable Name</th><th>Description</th></tr>
  <tr>
    <td><tt>JSILDirectory</tt></td>
    <td>The location of JSILc.exe.</td>
  </tr>
  <tr>
    <td><tt>ConfigDirectory</tt></td>
    <td>The location of the last configuration file that was loaded. Configuration files typically load starting with the command line, then solution file configurations, then assembly file configurations.</td>
  </tr>
  <tr>
    <td><tt>OutputDirectory</tt></td>
    <td>The OutputDirectory specified in the configuration file.</td>
  </tr>
  <tr>
    <td><tt>SolutionDirectory</tt></td>
    <td>The location of the solution being built, if a solution is being built.</td>
  </tr>
  <tr>
    <td><tt>AssemblyDirectory</tt></td>
    <td>The location of the assembly being translated, if an assembly (exe or dll) is being translated.</td>
  </tr>
  <tr>
    <td><tt>ContentProjectDirectory</tt></td>
    <td>The location of the content project being processed, if a content project is being processed.</td>
  </tr>
  <tr>
    <td><tt>Profile</tt></td>
    <td>The name of the profile being used.</td>
  </tr>
  <tr>
    <td><tt>Configuration</tt></td>
    <td>The name of the solution configuration that was built (if you built a solution).</td>
  </tr>
  <tr>
    <td><tt>Platform</tt></td>
    <td>The name of the solution platform that was built (if you built a solution).</td>
  </tr>
  <tr>
    <td><tt>Target</tt></td>
    <td>The name of the solution target that was built (if you built a solution).</td>
  </tr>
</table>

