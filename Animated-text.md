# Animated Text
this script adds cool animations to the characters in your text boxes. Its pretty sweet

## Configuration
the top of the script has a few options for additional effects the script handles automatically.

### DROP_IN
enabling this effect will make each character appear slightly above it's target location in the text box, and slowly drift down into place. This affect stacks if the character has an animation as well. An additional parameter, DROP_HEIGHT adjusts the height offset that characters would start from.


### SKIP_CHAR
Enable or disable hitting a button to skip drawing characters one-by-one.
true means players can skip, false means they can't.

  # If using Galv's message background script,
  # This will add a subtle floating effect to the text box, and all
  # characters inside. PLACE THIS SCRIPT BELOW GALV'S MESSAGE BACKGROUND.
  GALV_ANI    = false