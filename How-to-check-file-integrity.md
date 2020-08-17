1. Compute hash for downloaded file
    - Windows `certUtil -hashfile Awakened-PoE-Trade-Setup-1.0.0.exe SHA512`
    - Linux `sha512sum Awakened-PoE-Trade-1.0.0.AppImage`
2. Open "Build ID" link from table below, copy file hash under `sha512: FILE_HASH_TO_COPY`
3. Open [CyberChef](https://gchq.github.io/CyberChef/#recipe=From_Base64('A-Za-z0-9%2B/%3D',true)To_Hex('None',0)). Paste copied hash to Input field
4. Compare if hashes are equal. You don't need to look at every letter, the first or last five are enough. Because if the file is modified, the hash will change dramatically.

*Scroll down below the table to see a how-to screenshot.*

| Version | Build ID |
|---------|----------|
| 2.4.0   | [Windows](https://github.com/SnosMe/awakened-poe-trade/runs/992416923#step:6:1)<br>[Linux](https://github.com/SnosMe/awakened-poe-trade/runs/992416935#step:7:1) |
| 2.3.0   | [Windows](https://github.com/SnosMe/awakened-poe-trade/runs/861610919#step:6:1)<br>[Linux](https://github.com/SnosMe/awakened-poe-trade/runs/861610916#step:7:1) |
| 2.2.0   | [Windows](https://github.com/SnosMe/awakened-poe-trade/runs/821800411#step:6:1)<br>[Linux](https://github.com/SnosMe/awakened-poe-trade/runs/821800368#step:7:1) |
| 2.1.0   | [Windows](https://github.com/SnosMe/awakened-poe-trade/runs/809107683#step:6:1)<br>[Linux](https://github.com/SnosMe/awakened-poe-trade/runs/809107668#step:7:1) |
| 2.0.0   | [Windows](https://github.com/SnosMe/awakened-poe-trade/runs/803099218#step:6:1)<br>[Linux](https://github.com/SnosMe/awakened-poe-trade/runs/803099195#step:7:1) |
| 1.3.0   | [Windows](https://github.com/SnosMe/awakened-poe-trade/runs/790297921#step:6:1)<br>[Linux](https://github.com/SnosMe/awakened-poe-trade/runs/790297932#step:7:1) |
| 1.2.0   | [Windows](https://github.com/SnosMe/awakened-poe-trade/runs/644623542#step:6:1)<br>[Linux](https://github.com/SnosMe/awakened-poe-trade/runs/644623530#step:7:1) |
| 1.1.0   | [Windows](https://github.com/SnosMe/awakened-poe-trade/runs/626885803#step:6:1)<br>[Linux](https://github.com/SnosMe/awakened-poe-trade/runs/626885830#step:7:1) |
| 1.0.1   | [Windows](https://github.com/SnosMe/awakened-poe-trade/runs/616557631#step:6:1)<br>[Linux](https://github.com/SnosMe/awakened-poe-trade/runs/616557677#step:7:1) |
| 1.0.0   | [Windows](https://github.com/SnosMe/awakened-poe-trade/runs/615887834#step:6:1)<br>[Linux](https://github.com/SnosMe/awakened-poe-trade/runs/615887857#step:7:1) |
| 0.17.0  | [Windows](https://github.com/SnosMe/awakened-poe-trade/runs/565377172#step:6:1)<br>[Linux](https://github.com/SnosMe/awakened-poe-trade/runs/564725829#step:7:1) |

[[/images/file-hash-how-to.png]]