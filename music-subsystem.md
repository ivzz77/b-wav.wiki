## on the subject of music offset

this could have a variety of sources, from hardware & software of metal and flesh \
the best offset is the one a player ch oses which feels best for themself, but that doesn't necessarily mean any particular offset on the software side \
-> TODO add diagram of what i mean\

as for how to deal with determining what portion of the offset is relevant for gameplay syncing (especially for online play), uhhhh \
TODO figure out


the music offset should be obtained through conditions that are close to real gameplay; ideally do so in an in engine tutorial with a representative music & `.chart` already loaded




## music annotations (chart)
each individual background music track (a.k.a the battlefield for a match) will have a file of annotations containing information about the notes & time signature/bpm changes \
the format can be anything, but for now we will use the `.aff` format used by (arccreate)[https://github.com/Arcthesia/ArcCreate] \
it is a plaintext format with `;` as delimiters between entries which might be a note, hold note, timing event, etc

for clarity we will use `.chart` to refer to such a file for our purposes. \
we will use the term 'note' to refer to a note annotation within the `.chart` (which represents a note in game)


for more information, see -> TODO link to music gameplay explanation \
unless ill just put that in here too



## the music loader
it may be possible that loading the `.chart` all at once may lead to variable amounts of offset for variable lengths of file, but for simplicity we will do that for now (as of fall 2026)


the `.chart` format is designed to be easily modified by a human, but it will need to be interpreted and stored in data structures when loaded by the game. \
the 3 relevant types of annotations, tap, hold, timing event, will be added to different queues.


the single music audio file to be loaded will be played back in chunks, with boundaries set by timing events in the `.chart`. \
this is to ensure that the internal time tracked by the game process does not drift from the progress through the physical music playback. each of these loads should respect a player's offset. even if such loads will cause lag spikes, music drift caused by this should be bounded & consistent, hopefully.

the physical playback of music is independent from the central timekeeping of the game server, so audio loads can happen at any time according to player offset, and accomodate different offsets for players in an online match.



## annotation playback
the game will have 2 'lanes' of notes playing back simultaneously (room for expansion on this eventually) \
1 should be for tap notes (in the format of `(timing, num)` in the `.aff` format \
	where `timing` is the timestamp in (miliseconds after start of music) at which such a note should be played
1 should be for hold notes


