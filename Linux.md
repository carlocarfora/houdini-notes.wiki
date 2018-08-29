#### ffmpeg image sequence to video

Command to create video from image sequence using ffmpeg

    ffmpeg -r 60 -f image2 -s 1920x1080 -i pic%04d.png -vcodec libx264 -crf 25  -pix_fmt yuv420p test.mp4

#### Bash script to source Houdini environment / run Houdini

Got this tip from the odforce forums, I use the license server so the second pushd part is only needed if you also use it.

The line starting vblank is also particular to my type of laptop which has an nvidia optimus setup.

    #!/bin/bash

	pushd /opt/hfs16.0.557
	source houdini_setup
	popd

	pushd /opt/hfs16.0.557/houdini/sbin
	./sesinetd
	popd

	vblank_mode=0 primusrun houdini

#### Image sequence to gif

Command to create gif from image sequence using imagemagick. Adjust scale and fuzz to balance quality/size.

	convert -scale 30% -delay 4 -loop 0 -layers Optimize -fuzz 10% *.jpg restfields.gif

