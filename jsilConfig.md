The JSIL script loader (contained in <tt>JSIL.js</tt>) is responsible for loading the scripts necessary to run a JSIL game or application. The script loader (and other parts of JSIL) read configuration settings from a global variable named <tt>jsilConfig</tt>.

## jsilConfig format
The jsilConfig object is a JSON-style dictionary. The following keys can be provided:

<table>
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
    <td></td>
  </tr>


</table>