## SSD Upgrade and Cooling

My HP Z2 Mini G1a came with a Samsung 2TB NVME SSD which is far below my internal storage needs, and I wanted to make use of the second M.2 NVME slot on the mainboard. While the [service guide](https://kaas.hpcloud.hp.com/pdf-public/pdf_12139365_en-US-1.pdf) clearly lists the part number P33960-001 for a separate heatsink, it was nowhere to obtain in Germany and HP's part picker listed it at more than 60€ which I found a bit steep.

Opening the case made clear, that there's not much space between the SSDs and the fans for the CPU heatsink. Plus the original heatsink appears quite flimsy with a height of just around 3.5 mm and the bracket being the closest part to the fan underside.

So here's my final recommendation after trying out several third-party SSD heatsinks:
Go for the [BeQuiet! MC1](https://www.bequiet.com/de/accessories/2251), it should leave slightly more space to the fans than the original - even with the supplied 1mm thermal pads. At the same time, it appears a bit beefier (5mm height) than the original heatsink (3.5mm height). Plus, it supports dual-sided SSDs with its metal bracket design.

Some quick temperature testing with Sandisk Dashboard and CrystalDiskMark in an otherwise idle system show peak temperatures below 50°C, going back to 40°C CPU temperature level within less than a minute.

No recommendation for:
* [BeQuiet! MC1 Pro](https://www.bequiet.com/de/accessories/2252): collides with the fan housing by almost 2mm, even with 0.5 mm thermal pads
* [EZDIY-FAB M.2 SSD Heatsink](https://ezdiy-fab.com/collections/m-2-ssd-heatsink-series/products/high-performance-m-2-ssd-heatsink): touches the fan housing, even with the original 0.5 mm thermal pads

### Images

![HP Z2 Mini G1a with open case](https://github.com/user-attachments/assets/7588769e-42f7-4b5f-8a88-d65328af3b04)
****HP Z2 Mini G1a with open case, the SSDs can be found underneath the cooling fans****


![Original 2TB Samsung SSD and HP heatsink](https://github.com/user-attachments/assets/ee9cdd2c-b02e-408b-a996-eb3d2ac430ae)
****Original 2TB Samsung SSD and HP heatsink****


![New 8TB WD_BLACK SN850X SSDs with BeQuiet! MC1 heatsinks](https://github.com/user-attachments/assets/f5ef8b11-76e5-437e-ae4e-db8b0280bcaf)
****New 8TB WD_BLACK SN850X SSDs with BeQuiet! MC1 heatsinks****


![WD_BLACK SN850X SSD underside with extra 1mm thermal pad in less populated area for increased stability](https://github.com/user-attachments/assets/edf83465-5b79-4503-9676-5616cdb0a9a7)
****WD_BLACK SN850X SSD underside with extra 1mm thermal pad in less populated area for increased stability and improved heat transfer****