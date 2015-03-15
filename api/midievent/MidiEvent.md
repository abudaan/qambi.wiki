####MIDI Events

Some MIDI events are only sent over a specific channel, these events are called channel events.



<br>
#####.ticks
>Number, read only

Position of the event in ticks


<br>
#####.type
>Number, read only

MIDI type of the event, see [[Sequencer|sequencer#note_off]]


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


#####.channel
>Number, read only

The MIDI channel that this event gets sent to during playback. Has only effect if you send MIDI event to an external soft- or hardware MIDI device.


<br>
#####.command
>Number, read only

Has the same value a `type`


<br>
#####.status
>Number, read only

The sum of `command` and `channel`, for example if you create a note on event for channel 3, the value of `status` will be 144 + 3 = 147.


<br>
- - -
*only available for note on and note off events:*
- - -

<br>
#####.note
>Object, read only

A [[Note|Note]] object based on the event's note number

<br>
#####.noteName
>String, read only

The full note name of event's note, e.g. C4

<br>
#####.noteNumber
>Number, read only

The note number, same as `data1`

<br>
#####.velocity
>Number, read only

The velocity, same as `data1`

<br>
#####.octave
>Number, read only

The octave of the event's note.

<br>
#####.frequency
>Float, read only

The frequency of the event's note.


<br>
- - -
*only available for tempo events:*
- - -

<br>
#####.tempo
>Number, read only

The tempo in BPM of the tempo event

<br>
- - -
*only available for time signature events:*
- - -

<br>
#####.nominator
>Number, read only

The nominator of the new time sigature, e.g. **6**/8

<br>
#####.denominator
>Number, read only

The denominator of the new time sigature, e.g. 6/**8**



