tutorial video eventually skull emoji please be patient i'm slow

If you use this, please credit Lordaloa

https://github.com/SuedOnAIM/RF-Modding-Depot/releases
download Lordaloa's tweaked melee bash prefab from here
drag and drop the melee bash object prefab into your gun's hierarchy  
![](https://media.discordapp.net/attachments/327766162022596608/1281449011362140244/image.png?ex=66dbc1e4&is=66da7064&hm=e76cf3b072e1b04acbb45fbb22f7119e60b9f9e028ac6e64e5674ff3a9e46eb5&=&format=webp&quality=lossless&width=1059&height=671)

you'll need two inspector windows
i added mine next to the hierarchy window for simplicity  
![](https://media.discordapp.net/attachments/327766162022596608/1281449193449328681/image.png?ex=66dbc20f&is=66da708f&hm=e50adc9e818c4b8902677fbb957ba892d99ddab76de33f1d194d8a7c9ce96cac&=&format=webp&quality=lossless&width=1288&height=671)  

select your weapon object and lock one of the inspector windows  
![](https://media.discordapp.net/attachments/327766162022596608/1281449486224195625/image.png?ex=66dbc255&is=66da70d5&hm=1a93cc71f6145a311b47906612158916a53494a5eb73b1beb28ec11ef318bf65&=&format=webp&quality=lossless&width=550&height=279)  

after it's locked, click on the melee bash object  
![](https://media.discordapp.net/attachments/327766162022596608/1281449660355182592/image.png?ex=66dbc27f&is=66da70ff&hm=1ff080a9d1f474e3680053ab2d9ca4099f6d202601d1963d625841ed29b46be1&=&format=webp&quality=lossless&width=720&height=337)  

then switch to the unlocked inspector tab  
you should see the melee bash object in one window and the weapon component in the other window  
![](https://media.discordapp.net/attachments/327766162022596608/1281449749668696217/image.png?ex=66dbc294&is=66da7114&hm=ea91889eb294dbbab29de54e8ab36fe26d731315940c4d37c681bf5d02b8f85f&=&format=webp&quality=lossless&width=720&height=502)

  
assign the animator and weapon targets by dragging the components from the weapon object into the correct slots in the melee window  
![assign targtes](https://github.com/user-attachments/assets/b14eab6c-d9ac-46cd-a863-36d1b7c26071)  
  

i'm just gonna assume you already made a melee bash animation and made it a clip during import

in the animator, make a new trigger parameter called melee  
make a new animation state with the "melee" trigger  
that's what makes the animation play when the player presses Left Alt  
![animator](https://github.com/user-attachments/assets/3d900e35-05b2-4f99-9cd6-765c8631a8ee)
  

once the animator's set up,
unlock your inspector window and click on the melee bash object again  
![](https://cdn.discordapp.com/attachments/327766162022596608/1281451278794358814/image.png?ex=66dbc401&is=66da7281&hm=44829fdca955e7b9a9f13e3fe0fcfa5e3f355bfd96cc168825e23c911d10b22a&)  

  
assign the numbers for your melee damage like you would for a melee weapon in the data container  
the audio source is for the audio that plays when you sucessfully hit a bot  
![](https://cdn.discordapp.com/attachments/327766162022596608/1281451541919694900/image.png?ex=66dbc43f&is=66da72bf&hm=3d98464899661152c406a29ecd1d581286a0719ec324fe1ba86c3de8f77f2039&)  

  
cooldown is how long your melee animation is  
action delay is when the impact should happen during the animation (so your animation has time to wind up before the hit)  
melee range is how far the bash will reach  
melee radius is how wide the bash will reach  
melee damage is how much damage it deals  
balance damage is how much damage it does to the target's balance  