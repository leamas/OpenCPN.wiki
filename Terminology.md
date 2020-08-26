### System install path
The typically read-only path used when installing plugins using legacy packages. Examples includes `/usr` on linux, `C:\Program Files (x86)` on windows and `/Applications` on macos. 

  
### User install path
The r/w path used to install plugins. Examples includes `~/.local` on linux, `~/Library/Applications` on macos and `%LOCALAPPDATA%` or `%HOME%\Appdata\Local` on windows </dd>. See [Installation paths](Installation-paths):

### User config path
The user-writable directory for configuration files for example ocpn-plugins.xml:

<table>
<tr>  
      <td> debian </td>
      <td> ~/.opencpn </td>
</tr>
<tr>  
      <td> flatpak </td>
      <td> ~/.var/app/org.opencpn.OpenCPN/config/opencpn </td>
<tr>
<tr>  
      <td> Windows </td>
      <td> C:\ProgramData\opencpn\</td>
</tr>
<tr>  
      <td> Macos </td>
      <td> *~/Library/Preferences/opencpn </td>
</tr>
</table>


### System config path
The readonly directory for configuration files for example ocpn-plugins.xml:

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
