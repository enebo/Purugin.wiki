For 2 dimension drawings you actually only need 'forward' and 'turnright' to make any drawing.  But that is tedious.  Here is a description of all the movement commands:

|_. command |_. description |
| forward {amount} | How far to advance your creature |
| backward {amount} | Move in opposite direction you are facing by amount |
| turnleft {degrees} | counter-clockwise horizontally by degrees amount |
| turnright {degrees} | clockwise horizontally by degrees amount |
| turnup {degrees} | counter-clockwise vertically by degrees amount |
| turndown {degrees} | clockwise vertically by degrees amount |

As you experiment and start making your own drawings, you will make use of all of these.  The biggest challenge to using Purogo, is visualizing which direction your creature is facing at each point in time.  When you move into 3 dimensions it gets even more difficult to keep things straight.  Even though it might be tempting to try 3D we will hold off and learn another valuable tool: marking locations.

Sometimes navigating back to a desirable location from your current location is painful.  Sure you can set the block type to none and retrace your steps, but that isn't fun.  It is also tougher than it sounds in practice.  Purogo drawings can save locations using the 'mark' command.  Lets make a drawing using 'mark' now:

```ruby
turtle("asterisk") do |*args|
  length = (args[0] or 5).to_i

  mark "center"  
  8.times do |i|
    turnright i*45
    forward length
    goto "center"
  end
end
```

First a note: 

```ruby
  length = (args[0] or 5).to_i
```

Is the same as:

```ruby
  if args[1]
    length = args[1].to_i
  else
    length = 5
  end
```

Ruby can be made verse terse and concise.  You may want to use this shortened form for future drawings just to reduce your drawing size.  Now back to mark.  The first thing you will notice is we set a mark and give it a label of "center".  What this means is we are saving the location at this point in the drawing for safe keeping.  Right after the mark we perform a loop eight times and pass the loop number in as a variable i (So will be 0,1,2,3,4,5,6,7).  The next thing we do is turn 'i * 45'.  You can see that each time we loop our angle we turn right grows by 45 degrees.  Next we move a length forward.  Then we goto "center".  This does exactly what you think.  We will move our creature back to the point we saved at the beginning.  Cool.

Let's move on to learn about how we can make our drawings more modular and potentially much more readable in [[Purogo-MakingNamedBlocks]].
