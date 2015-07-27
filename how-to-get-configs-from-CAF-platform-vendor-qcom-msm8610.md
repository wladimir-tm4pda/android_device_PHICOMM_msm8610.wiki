Define desired ver acc.to

**platform_vendor_qcom_msm8610**:

https://www.codeaurora.org/xwiki/bin/QAEP/platform_vendor_qcom_msm8610

**Detailed (Releases):**

https://www.codeaurora.org/xwiki/bin/QAEP/release
***
`cd working_dir`

`git init .`
****
for ALL versions (TAGS)

`git remote add caf git://codeaurora.org/quic/la/platform/vendor/qcom/msm8610.git`

`git pull caf`

***
or (for example) - if desired is:
> Date 	 Tag / Build ID 	 Chipset 	 Manifest 	 Android Version

> June 26, 2015  LA.BF.1.1.2.c1-00400-8x10.0  msm8610 LA.BF.1.1.2.c1-00400-8x10.0.xml 05.01.01

for ONE version (branch) (acc. to appr. TAG):

`git remote add -t LA.BF.1.1.2.c1 origin git://codeaurora.org/quic/la/platform/vendor/qcom/msm8610.git`

`git pull origin`

_-t LA.BF.1.1.2.c1 - 'here like branch_
***
to get only ONE version (acc to ONE tag)

`git pull origin --tag LA.BF.1.1.2.c1-00400-8x10.0`
***
select (switch to) desired TAG version

`git checkout tags/LA.BF.1.1.2.c1-00400-8x10.0`
***
check if all fine:

`git branch -a`

or

`git remote show caf`

 `\* remote caf`
 `Fetch URL: git://codeaurora.org/quic/la/platform/vendor/qcom/msm8610.git  `

 `Push URL: git://codeaurora.org/quic/la/platform/vendor/qcom/msm8610.git  `

 `HEAD branch: (unknown)  `

 `Remote branches:  `

 `LA.BF.1.1 tracked  `

 `LA.BF.1.1.1.c1_rb1 tracked  `

 `LA.BF.1.1.1.c1_rb1.1 tracked  `

 `LA.BF.1.1.1.c1_rb1.2 tracked  `

 `LA.BF.1.1.1.c2 tracked  `

 `LA.BF.1.1.1.c3_1 tracked  `

 `LA.BF.1.1.1.c4  `

`.....  `
***
look what to it can be switched to:

`git tag -l | grep 8x10 `

***
or just use local manifests with repo ;)

`<?xml version="1.0" encoding="UTF-8"?>`

`<manifest>`

  `<remote  name="github" fetch="git://github.com/" />`

  `<remote fetch="git://codeaurora.org/" name="caf" review="codeaurora.org"/>`

`...`

  `<project name="device/qcom/common" path="device/qcom/common" remote="caf" revision="LNX.LA.3.5.2.1.2"/>`



src: http://forum.xda-developers.com/showpost.php?p=54690877&postcount=137
***
Additional info:
**Android for MSM Project:**

https://www.codeaurora.org/xwiki/bin/QAEP/WebHome