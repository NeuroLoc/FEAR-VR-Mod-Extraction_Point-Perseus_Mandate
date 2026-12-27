# Security and antivirus warnings

[Русская версия](SECURITY_RU.md) · [Back to the project](README.md)

> [!WARNING]
> The scan results and audit below cover v1.3.0 only. The v1.3.1 archive has changed and has not been assessed in those reports.
>
> Chrome and Firefox users have reported blocked downloads of the **v1.3.0** 3-in-1 package. In the 9 December 2026 [VirusTotal report](https://www.virustotal.com/gui/file/9ead4a735cf4d903d85ef6bedfa98b10af9927d270844e2aa09fd8de2beb43ae), **27 of 64** engines flagged the archive. Results can change over time. If you see a warning, keep protection enabled and pause the installation.

[PlayGround.ru](https://www.playground.ru/fear/file/f_e_a_r_vr_modifikatsii_3v1_dlya_extraction_point_i_perseus_mandate_originalnoj_f_e_a_r-1893064) approved the same v1.3.0 archive for publication. Its file hash matches the GitHub release. The portal links to the same VirusTotal report, so its approval does not mean every scanner cleared the file.

## Why might a VR mod trigger a warning?

F.E.A.R. and its expansions were designed for a monitor. To make the camera follow your head and let you interact with the game using VR controllers, the mod changes how the game runs in memory. Security software may flag similar behavior in harmful programs. A false positive is possible, but the reason for each warning is still unknown.

## What did NeuroLoc check?

NeuroLoc investigated the reports and conducted a comprehensive static security audit of v1.3.0. Of 91 components rebuilt from source, **90 matched the release byte for byte**. The remaining component differed only in two timestamps. All ten plug-ins examined in response to the reported detections matched exactly.

The audit found no evidence of malicious functionality, including cryptocurrency mining, theft or unauthorized transmission of data.

The audit included static analysis of the source code, review of executable files and the build chain, and checks of whether distributed components corresponded to their source materials. The rebuild took place in the original development environment. The 25 remaining components were not fully verified against source code, and no dynamic analysis was performed in an isolated environment.

These results suggest that the antivirus warnings may be related to the VR mod's low-level interaction with the game engine. The author is aware of the issue and continues to focus on the project's security.
