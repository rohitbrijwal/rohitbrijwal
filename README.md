# Rohit Brijwal

Mechanical engineering student at Arya College, Jaipur · B.Tech 2028

[Engineering portfolio](https://rohit-brijwal-design-gk01.balancedcacao32.chatgpt.site/) &nbsp; / &nbsp; [LinkedIn](https://www.linkedin.com/in/rohit-brijwal-541674455/) &nbsp; / &nbsp; [Try CampusFix](https://campusfix-rb-workspace.balancedcacao32.chatgpt.site/bot)

I'm looking for a 45-day internship in mechanical design or maintenance. During my industrial training at North Western Railway in Ajmer, I followed the inspection and repair sequence for wheelsets. Here are two questions behind my projects.

## GK01 · How much does a lighter bracket bend?

Two aluminium mounts for a data logger came out just **0.09 g apart** in CAD. One uses 3 mm stock. The other keeps the 4 mm stock and cuts a window in the middle.

| Design | Calculated mass | Simulated displacement | Peak sampled stress |
| --- | ---: | ---: | ---: |
| 3 mm plate | 114.59 g | 0.3203 mm | 10.18 MPa |
| 4 mm plate with a window | 114.50 g | 0.2367 mm | 10.87 MPa |

Both simulations used the same load and a 2.5 mm mesh. The window cut displacement by 26.1%, but peak stress rose by 6.8%. On a finer mesh the stress difference rose to 10.7%. I'd check the fit and test vibration on a physical bracket before using it on a kart.

[Compare all three designs](https://rohit-brijwal-design-gk01.balancedcacao32.chatgpt.site/#project) · [Rotate the model and inspect the stress plots](https://rohit-brijwal-design-gk01.balancedcacao32.chatgpt.site/viewer.html)

## CampusFix · Who should fix a leaking tap?

> Hostel ke bathroom mein nal se paani leak ho raha hai

If you go by *bathroom* alone, this looks like a job for Housekeeping. The leaking tap is the useful clue. CampusFix suggests Maintenance and lets the student check the team before submitting.

I came up with CampusFix and designed the reporting workflow and backend logic. I used AI to help implement the app and test the rules. The demo covers 28 topics in Hindi, Hinglish and English. The test data comes from public NYC 311 records. Student feedback is still a separate step.

[Source and setup](https://github.com/rohitbrijwal/CampusFix) · [Live guest demo](https://campusfix-rb-workspace.balancedcacao32.chatgpt.site/bot) · [Test evidence](https://github.com/rohitbrijwal/CampusFix/blob/main/docs/TESTING.md)

**Course** &nbsp; Principles of Industrial Engineering · NPTEL · Jan–Apr 2026
