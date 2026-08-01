lokalt:  E:\WEBB_OFFLINE\clock_chords_Hiroaki_Tsushima


Past lifes dejavues

___
___


https://www.leafwindow.com/en/sound-frequencies-of-88-piano-keys-and-web-audio-api-en/

<img width="592" height="540" alt="image" src="https://github.com/user-attachments/assets/4232a9d3-ffd5-4a3f-9e85-ad3ee1070a3c" />



```


<script type="text/javascript">

    
   window.onload = function () {
   MIDI.loadPlugin({
   soundfontUrl: "./soundfont/",
   instrument: "acoustic_grand_piano",
   onprogress: function(state, progress) {
   console.log(state, progress);
   },
   onsuccess: function() {
   var delay = 0; // play one note every quarter second
   var note = 50; // the MIDI note
   var velocity = 127; // how hard the note hits
   // play the note
   MIDI.setVolume(0, 127);
   MIDI.noteOn(0, note, velocity, delay);
   MIDI.noteOff(0, note, delay + 0.75);
   }
   });
   };
    
   </script>


```