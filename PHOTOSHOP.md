![Front-end](https://frontendmasters.com/books/front-end-handbook/2018/images/spectrum.png)
# PHOTOSHOP
### [Go Footer](#footer)
- **[1.Increase trial day for photoshop 2018](#1-increase-trial-day-for-photoshop-2018)**

*** 
## 1. Increase trial day for photoshop 2018
### [Go Header](#photoshop)
```bash
cd /Library/Application\ Support/Adobe/Adobe\ Photoshop\ */AMT

sudo vim application.xml

<Data key="TrialSerialNumber">911997074887979240115317</Data>
=> Increment this number by one:
<Data key="TrialSerialNumber">911997074887979240115318</Data>

```

# Footer
### [Go Header](#photoshop)