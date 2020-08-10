This AHK (AutoHotkey) script uses the forward mouse button to take actions on the toast notifications.

Press (and hold) forward button and move the mouse:
 - up to allow the domain temporarily
 - down to dismiss the notification
 - left to allow the top-level of the domain
 - right to permanently ignore the domain



***


    ;dns mouse control forward button
    XButton2::
      MouseGetPos, start_x, start_y 
      keywait, XButton2, T0.2
      err := Errorlevel
      if (err)
      { 
        MouseGetPos, end_x, end_y 
        diff_x := start_x - end_x
        diff_y := start_y - end_y
        
        nozone := 50
        
        if(ABS(diff_y) < ABS(diff_x)){
          ;not much up or down
          if( diff_x > nozone ){
            ;left            
            if(select_toast()){
              ;3tabs allow
              Send {Tab}{Tab}{Tab}{Enter}
            }
          } else if( diff_x < -nozone ){
            ;right 
            if(select_toast()){
              ;6tabs ignore
              Send {Tab}{Tab}{Tab}{Tab}{Tab}{Tab}{Enter}
            }
          }
        } else {
          if(diff_y > nozone){
            ;up
            if(select_toast()){
              ;5tabs allow TMP
              Send {Tab}{Tab}{Tab}{Tab}{Tab}{Enter}
            }
          } else {
            ;down           
            if(select_toast()){
              Send {Delete}
            }
          }
        }
        return
      }
      else
      { 
        MouseClick, X2
        return
      }
    return
      
    select_toast()
    {
      ;Win Shift V, switch to toast notification
      SendInput #+{V}
      sleep, 100
      active := WinActive("New notification") or WinActive("ahk_class Windows.UI.Core.CoreWindow") or WinActive("ahk_exe ShellExperienceHost.exe")
      sleep, 100
      return active
    }


