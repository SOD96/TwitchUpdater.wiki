#Adding Games

Discord won't be 100% Accurate with names. Twitch might also call that game something different which can mess up your stream if you aren't streaming the right searchable game. I've included a function within the application to resolve this issue and it will search the games.txt file for information regarding the game that it has found you playing. It will then either change your twitch stream to whatever game you have listed there, or the title to whatever you have listed there. You have 100% control over what it does.

In order to add a game you need to either understand a bit of JSON or know how to copy and paste.

The standard Games.txt file looks like this.


    {
    	"games": {
    		"World of Warcraft": {
    			"name": "World Of Warcraft: Warlords Of Draenor",
    			"title": "Kickass Streaming Leveling",
    		},
    		"GarrysMod": {
    			"name": "Garry's Mod",
    			"title": "GMOD Fun",
    		},
    	}
    }


All you need to do, is copy the "GarrysMod" Section and everything within those brackets down one. Make sure there is a comma after the last bracket.

So let's say you wanted to add overwatch to the list.... it would look like this.


    {
    	"games": {
    		"World of Warcraft": {
    			"name": "World Of Warcraft: Warlords Of Draenor",
    			"title": "Kickass Streaming Leveling",
    		},
    		"GarrysMod": {
    			"name": "Garry's Mod",
    			"title": "GMOD Fun",
    		},
    		"Overwatch": {
    			"name": "Overwatch",
    			"title": "Overwatch Fun Stuff!",
    		},
    	}
    }

The name section means what the Game played is going to be.

The Title is the actual status/title of your stream.

If you need help building a games.txt file please let me know and i'll help you out :)