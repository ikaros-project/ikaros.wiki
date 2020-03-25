  * name: EyeModel
# Description #
* 0: models an eye
* 1: Model of two eyes with pupil control. Does almost nothing but could include a dynamical model of eye motion in the future"
# Example #
* description: A simple example
* ## Module ##
  * name: EyeModel
# Input #
* name: GAZE
* description: The horizontal and vertical eye direction (-1..1)
* optional: yes
* name: PUPIL_SPHINCTER
* description: The constriction input to the pupil
* name: PUPIL_DILATOR
* description: The dilation input to the puptil
# Output #
* name: PUPIL_DIAMETER
* size: 1
* description: Current diameter of the pupil
* name: OUTPUT
* size: 3
* description: Output for visualization of the left eye: (x, y, pupil_size)
# Link #
# Author #
* name: Christian Balkenius
* email: christian.balkenius@lucs.lu.se
* affiliation: Lund University Cognitive Science
* homepage: http://www.lucs.lu.se/Christian.Balkenius
# Files #
* 0: EyeModel.h
* 1: EyeModel.cc
* 2: EyeModel.ikc
