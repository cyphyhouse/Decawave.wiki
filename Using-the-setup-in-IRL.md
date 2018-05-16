
# Anchor placement
Anchor | x(m) |  y(m)   |  z(m)
--- | --- | --- | ---
0| 8.25| 0.155| 3.312
1| 0.155| 2.023| 3.208
2| 9.827| 10.426| 3.265
3| 0.155| 10.51| 3.2
4| 10.086| 2.38| 0.212
5| 0.155| 2.3| 0.211
6| 9.827| 10.05| 0.212
7| 0.155| 10.04| 0.214  

This assumes that the origin is at the corner wall near the Vicon Computer. The coordinate orientation matches the default Vicon orientation. To get both origins to match up, one can shift all anchor positions by a fixed amount.

# Getting data
All lab anchors are already running the latest firmware posted on this repository. To get position information, each robot will need a decawave chip running the Tag code.