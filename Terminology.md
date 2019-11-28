<dl>
  <dt id=system-install-path>System install path</dt>
  <dd> The typically read-only path used when installing plugins using legacy packages. Examples includes <code>/usr</code> on linux, <code>C:\Program Files (x86)</code> on windows and <code>/Applications</code> on macos. 
  </dd>
  
  <dt id=user-install-path>User install path</dt>
  <dd> The r/w path used to install plugins. Examples includes <code>~/.local</code> on linux, <code>~/Library/Applications</code> on macos and <code>%LOCALAPPDATA%</code> or <code>%HOME%\Appdata\Local</code> on windows </dd>
/ProgramData/opencpn/
  <dt> User config path </dt>
  <dd> The user-writable directory for configuration files for example ocpn-plugins.xml:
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
                <td> Macos < </td>
                <td> *~/Library/Preferences/opencpn </td>
             </tr>
          </table>
  </dd>
  <dt> System config path</dt>
  <dd> TBD  </dd>

</dl>