***
<br>cd
<br>mkdir -p ~/bin
<br>curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
<br>chmod a+x ~/bin/repo
<br>echo "export PATH=~/bin:$PATH" >> ~/.bashrc
<br>echo "export USE_CCACHE=1" >> ~/.bashrc
<br>git config --global user.email #{your.user.mail@github.com}
<br>git config --global user.name #{your user.name@gitgub.com}
<br>git config --global color.ui true
<br>#check if all fine:
<br>git config --global -l
<br>#mkdir -p {desired-sources} #in this exmpl: cm-11.0
<br>mkdir -p ./cm-11.0
<br>cd cm-11.0
<br>repo init -u git://github.com/CyanogenMod/android.git -b cm-11.0 2>&1 | tee -a sync.log
<br>#repo init -u git://github.com/CyanogenMod/android.git -b cm-10.2 2>&1 | tee -a sync.log
<br>#repo init -u https://github.com/omnirom/android.git -b android-4.4 2>&1 | tee -a sync.log
<br>#.. etc
<br>#sync repo
<br>date && date >> sync.log && /usr/bin/time -f "Total time: %E" repo sync -j8 2>&1 | tee -a sync.log && date >> sync.log && date
<br>##wait for about 1,5 hour on 100Mbps internet connection
<br>#OPTIONAL:
<br>#backup .repo (for maybe experiments on working sources);
<br>#/usr/bin/time -f "Total time: %E" 7z a -t7z -m0=Copy -mx=0 cm-12.0.mx0.dot.repo.7z .repo 2>&1 | tee -a cm-12.0.mx0.dot.repo.7z.arch.log
<br>#move arhive (about 15-25GB) to backup storage;
<br>#there are no need to compress '.repo' with compression; there are already 'pack' arhives;
<br>#for restore here - remove all but .repo and run 'repo sync'; 
<br>#alternatively - create new folder && extract arhive into .repo && run 'repo sync -l'
<br>## "-l" -- syncs repo locally (without internet connection);
<br>#clone device tree
<br>mkdir -p ./device/PHICOMM/msm8610
<br>cd ./device/PHICOMM/msm8610
<br>git init .
<br>git remote add origin https://github.com/wladimir-tm4pda/android_device_PHICOMM_msm8610.git
<br>git fetch origin
<br>#git checkout {desired-branch} #in this exmpl: cm-11.0
<br>git checkout cm-11.0
<br>ls -la #check if device files is present
<br>cd
<br>cd cm-11.0
<br>source ./build/envsetup.sh
<br>lunch cm_C230w-eng
<br>#or lunch -- and select desired type of build
<br>#lunch omni_C230w-eng - 4omni/TWRP
<br>#run compiling
<br>date && date >> make.log && /usr/bin/time -f "Total time: %E" make -j4 recoveryimage 2>&1 | tee -a make.log && date >> make.log && date
<br>##wait for about 0.5 hour on intel core i5 (cm sources); on omni - more quickly ;)
<br>#resulting recovery.img:
<br>cd $OUT
<br>#to load recovery.img into phone:
<br>adb reboot bootloader
<br>fastboot devices
<br>fastboot boot recovery.img
<br>#for flash: fastboot flash recovery recovery.img
***
<br>**additional info:**
<br>@xdauniversity Post: Porting ClockworkMod Recovery to a New Device
<br>http://xda-university.com/as-a-developer/porting-clockworkmod-recovery-to-a-new-device
<br>@xdadevelopers Post: [GUIDE] Compile CWM Recovery
<br>http://forum.xda-developers.com/showthread.php?t=1866545
<br>@xdadevelopers Post: [DEV]How to compile TWRP touch recovery
<br>http://forum.xda-developers.com/showthread.php?t=1943625
<br>
<br>@xdadevelopers Post: [ROM] CWM11 recovery and Philz Touch port for Phicomm c230w (working)
<br>http://forum.xda-developers.com/android/general/rom-cwm11-recovery-port-phicomm-c230w-t2871370
<br>@xdadevelopers Post (details):
<br>http://forum.xda-developers.com/showpost.php?p=62044653&postcount=394