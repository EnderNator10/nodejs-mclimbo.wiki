go into server/limbo.js
![](https://i.imgur.com/AUKlwv7.png)
edit the function broadcast from

 function broadcast(msg){
    var msg = {
      translate: 'chat.type.announcement',
      "with": [
        '§0§l§nLimbo Gardian',
        msg
      ]
    };
    client.write("chat", { message: JSON.stringify(msg), position: 0 });
  }

to 

 function broadcast(msg){
    var msg = {
      translate: 'chat.type.announcement',
      "with": [
        'Broadcaster Name',
        msg
      ]
    };
    client.write("chat", { message: JSON.stringify(msg), position: 0 });
  }

and replace broadcaster name with the name of the limbo gaudian!
ps if u wana use colors use color codes from [http://minecraft.tools/en/color-code.php](http://minecraft.tools/en/color-code.php)