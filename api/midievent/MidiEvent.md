<br>
#####.ticks
>Number, read only

Position of the event in ticks


<br>
#####.type
>Number, read only

MIDI type of the event, see [[Sequencer|sequencer#midi-messages]]


<br>
#####.data1
>Number, read only

The data1 byte of the MIDI event.


<br>
#####.data2
>Number, read only

The data2 byte of the MIDI event.

<br>
- - -
*only available for channel events:*
- - -


#####.channel
>Number, read only

Only available for channel events: the MIDI channel that this event gets sent to during playback. Has only effect if you send MIDI event to an external soft- or hardware MIDI device.


<br>
#####.command
>Number, read only

Only available for channel events, has the same value a `type`


<br>
#####.status
>Number, read only

Only available for channel events, is the sum of `command` and `channel`, for example if you create a note on event for channel 3, the value of `status` will be 144 + 3 = 147.


<br>
- - -
*only available for note on and note off events:*
- - -

<br>
#####.note

<br>
#####.noteName

<br>
#####.noteNumber

<br>
#####.velocity

<br>
#####.octave

<br>
#####.frequency


<br>
- - -
*only available for tempo events:*
- - -

<br>
#####.tempo


<br>
- - -
*only available for time signature events:*
- - -

<br>
#####.nominator

<br>
#####.denominator



