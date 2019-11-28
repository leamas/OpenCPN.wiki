<dl>
  <dt id=system-install-path>System install path</dt>
  <dd> The typically read-only path used when installing plugins using legacy packages. Examples includes <code>/usr</code> on linux, <code>C:\Program Files (x86)</code> on windows and <code>/Applications</code> on macos. 
  </dd>
  
  <dt id=user-install-path>User install path</dt>
  <dd> The r/w path used to install plugins. Examples includes <code>~/.local</code> on linux, <code>~/Library/Applications</code> on macos and <code>%LOCALAPPDATA%</code> or <code>%HOME%\Appdata\Local</code> on windows </dd>

  <dt> User config path </dt>
  <dd> The user-writable directory for configuration files for example ocpn-plugins.xml:
  <br/>
  <table>
   <tr>  
      <td> debian </td>
      <td> ~/.opencpn </td>
   </tr>
   <tr>  
      <td> flatpak </td>
      <td> ~/.opencpn </td>
   </tr>
   <tr>  
      <td> Windows </td>
      <td> C:\ProgramData\opencpn/</td>
   </tr>
   <tr>  
      <td> Macos </td>
      <td> *~/Library/Preferences/opencpn </td>
   </tr>
  </table>
  </dd>
  <dt> System config path</dt>
  <dd> The readonly directory for configuration files for example ocpn-plugins.xml:
  <br/>
  <table>
    <tr>  
       <td> debian </td>
       <td> /usr/share/opencpn </td>
    </tr>
    <tr>  
       <td> flatpak </td>
       <td> /app/share/opencpn </td>
    </tr>
    <tr>  
       <td> Windows </td>
       <td> C:\Program Files (x86)\OpenCPN </td>
    </tr>
    <tr>  
       <td> Macos </td>
       <td> ~/Desktop/OpenCPN.app/Contents/SharedSupport </td>
    </tr>
  </table>
  </dd>
 
</dl>
