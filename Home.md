Welcome to our Video Mapping Tool.

Your task is to accurately draw rectangles around people in each video. We need this so that we can train a computer to understand people's location indoors from a fisheye lenses.

## Instructions
1. We need you to draw an accurate box around each person you see in video
2. We recommend you draw *one* person at a time from each video end to end and then rewind to the start for the next person
3. You can skip ahead frames (hold down 's') if the person does not move, or if the rectangle accurately follows the person's path. 
4. If you don't see any people in the video for that frame then don't draw any rectangles
5. If the person disappears then delete the rectangle that represented that person


## How accurate do you need to be?
We require a tight rectangle covering all of the person visible in that video frame.

For example:
### Good:
![](https://raw.githubusercontent.com/wiki/xysense/BeaverDam/images/good_1.png)
![](https://raw.githubusercontent.com/wiki/xysense/BeaverDam/images/good_2.png)
### Bad:
![](https://raw.githubusercontent.com/wiki/xysense/BeaverDam/images/bad_1.png)
![](https://raw.githubusercontent.com/wiki/xysense/BeaverDam/images/bad_2.png)


## Keyboard Shortcuts

- `a` step back 1 frame
- `b` step forward 1 frame
- `space` play/pause
- `d` delete selected rectangle
