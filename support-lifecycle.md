```mermaid
---
---
config:
  gantt:
    displayMode: compact
    tickInterval: 1month
    leftPadding: 120
    axisFormat: '%y/%m'
    barGap: 10
    sectionFontSize: 14
  theme: forest
---
gantt
    title Harvester Prime Support Lifecycle
    todayMarker off

    section Harvester 1.5   
        1.5.0           :active,b1, 2025-03-27, 1M
        1.5.1+1         :crit,b2, after b1, 6M
        1.5.x (maintenance support) :done,after b2, 12M
    section Rancher 2.11
        2.11.0         :active,a1, 2025-03-26, 1M
        2.11.1+        :crit,a2, after a1, 6M
        2.11.x (maintenance support)          :done,after a2, 12M
    section Harvester 1.6
        1.6.0          :active,bb1, 2025-07-30, 1M
        1.6.1+          :crit,bb2, after bb1, 6M
        1.6.x (maintenance support) :done,after bb2, 12M
    section Rancher 2.12
        2.12.0          :active,aa1, 2025-07-30, 1M
        2.12.1+        :crit,aa2, after aa1, 6M
        2.12.x (maintenance support)          :done,after aa2, 12M
    section Harvester 1.7
        1.7.0          :active,bbb1, 2025-11-30, 1M
        1.7.1+          :crit,bbb2, after bbb1, 6M
        1.7.x (maintenance support) :done,after bbb2, 12M
    section Rancher 2.13
        2.13.0          :active,aaa1, 2025-11-30, 1M
        2.13.1+        :crit,aaa2, after aaa1, 6M
        2.13.x (maintenance support)          :done,after aaa2, 12M



```