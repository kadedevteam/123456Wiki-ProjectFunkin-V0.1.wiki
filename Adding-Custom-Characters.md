**SOURCE CODE VARIENT NECCESARY!!**
# Adding Custom Characters
to begin add in your PNG and XML files in `assets/shared/images/characters`. Then head over to `source/CharacterData` and create a new 'case' statement with your characters name in the case statement, ex: `case 'billy':`, then copy the code from the dad case or just copy this:
```
case 'dad':
// DAD ANIMATION LOADING CODE
	tex = Paths.getSparrowAtlas('DADDY_DEAREST');
	frames = tex;
	animation.addByPrefix('idle', 'Dad idle dance', 24);
	animation.addByPrefix('singUP', 'Dad Sing Note UP', 24);
	animation.addByPrefix('singRIGHT', 'Dad Sing Note RIGHT', 24);
	animation.addByPrefix('singDOWN', 'Dad Sing Note DOWN', 24);
	animation.addByPrefix('singLEFT', 'Dad Sing Note LEFT', 24);

	addOffset('idle');
	addOffset("singUP", -6, 50);
	addOffset("singRIGHT", 0, 27);
	addOffset("singLEFT", -10, 10);
	addOffset("singDOWN", 0, -30);

	playAnim('idle');
```
## XML Lineups
The format used here is:
```
animation.addByPrefix('idle', 'Dad idle dance', '24');
```
which means the `animation.addByPrefix` is the main animation adding code, the the `'idle'` is the name of the animation, `'Dad idle dance'` is the xml name of the animation and the `'24'` is the speed of the animation.

so line up all of this matching your characters xml file. this would mean i would change `animation.addByPrefix('idle', 'Dad idle dance', '24');` to `animation.addByPrefix('idle', 'billy idle', '30');`, and so on with the other ones

then with the last ones `addOffset` is just adding certain offset to each statement, if animations are out of boundires or not positioned correctly.

## Offset Helper
to fix offset in your character, head over to the command prompt (same to build game with), and insert "lime test aniDebug -launch", this can open a animation debug window. first choose your character using the character drop down menu. then you can press space to change animations. 

It will cycle through all the selected characters animations, you can then position all of them to fit the idle animation accordingly. position them correctly and on each animation it shows two digits, out those two digits acordingly into 'CharacterData.hx'.

Now if your character is floating or not in the right position as seen below but all animation cycles are correct, then simply go to 'CharacterData.hx' and change the `addOffset('idle');` to `addOffset('idle', 0, 0);` now you can adjust the positions; numbers are put in this order `(x, y)`
### Controls
- Arrow Keys to position
- Shift+Arrow Keys to move 10x Faster
- Space to cycle through animations 

Now Once everythings done build your game select your character and make sure everything's correct