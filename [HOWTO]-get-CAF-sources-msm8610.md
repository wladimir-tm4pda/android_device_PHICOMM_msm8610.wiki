get according to: <https://www.codeaurora.org/xwiki/bin/QAEP/WebHome>

latest 4.4.4 according to: <https://www.codeaurora.org/xwiki/bin/QAEP/release> is:  
>Date 	 Tag / Build ID 	 Chipset 	 Manifest 	 Android Version  
>January 08, 2015  LNX.LA.3.5.1-09810-8x10.0  msm8610 LNX.LA.3.5.1-09810-8x10.0.xml 04.04.04

commands:  

    mkdir -p caf
    cd caf
    repo init -u git://codeaurora.org/platform/manifest.git -b release -m LNX.LA.3.5.1-09810-8x10.0.xml --repo-url=git://codeaurora.org/tools/repo.git --repo-branch=caf-stable 2>&1 >> sync.log  
    date && date >> sync.log && /usr/bin/time -f "Total time: %E" repo sync -j8 2>&1 | tee -a sync.log && date >> sync.log && date

\#Total time: 7:02:39  
\#Thu Jul 30 15:48:19 EEST 2015  
\#ifconfig: RX bytes:38018781150 (38.0 GB) TX bytes:1947081283 (1.9 GB)  

\#Additionally:  

    /usr/bin/time -f "Total time: %E" 7z a -t7z -m0=Copy -mx=0 caf_msm8610_LNX.LA.3.5.1-09810-8x10.0_mx0.dot.repo.7z .repo 2>&1 | tee -a caf_msm8610_LNX.LA.3.5.1-09810-8x10.0_mx0.dot.repo.arch.log  
\# Everything is Ok
\# Total time: 1:07:46  
\# 37917712746 Jul 30 17:21 caf_msm8610_LNX.LA.3.5.1-09810-8x10.0_mx0.dot.repo.7z  

*and backup archive to backup storage for future usage;*  

*for restore locally:*  
extract arhive:  

    7z x -o/home/wladimir_tm/cm-11.0 cm11.mx0.dot.repo.7z  
sync locally:  

    repo sync -j8 -l  

===================
most interested in: __platform/vendor/qcom/msm8610__  
<https://www.codeaurora.org/cgit/quic/la/platform/vendor/qcom/msm8610/>