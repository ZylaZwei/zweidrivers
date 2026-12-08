

/////////// 2019 MACBOOK PRO 16' AMD RADEON PRO 5300M ONLY //////////// 

--- AMD 26.10.2 WIP ---

1. [AMD 26.6.1](https://www.amd.com/en/resources/support-articles/release-notes/RN-RAD-WIN-26-6-1.html) 
2. [AMD 25.2.1](https://www.amd.com/en/resources/support-articles/release-notes/RN-RAD-WIN-25-2-1.html)

1. Download or clone this repository 
2. Download the official AMD driver matching your GPU
3. Uninstall your existing GPU driver using DDU or RAPR
4. Run official AMD driver installer you got in step 2. Installation will fail that is normal,  just close its window.
5. Now from extracted package, right-click `install.cmd` and "Run as admin".
6. In cmd select an option that match your GPU and AMD driver version that you've downloaded
8. To install AMD Software - run `C:\AMD\AMD-Software-Installer\Packages\Drivers\Display2\WT6A_INF\B...\ccc2_install.exe` (use `Display` if `Display2` doesn't work/exist), or download from MS Store.
9. Reboot
10. Open Radeon Software and tweak your graphics.


