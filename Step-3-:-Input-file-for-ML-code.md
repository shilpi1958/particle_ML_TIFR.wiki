Next steps:
<br>
Making input files for the ML code: <br>
(1) Make a sorted array that stores all stable particles from pythia.event (stable is decided by requiring pythia.event.status() > 0
<br>
<br>
(2) then write (p_x, p_y, p_z, E, id) for the first 100 stable particles to a text file.  If you choose to write it in plain text, each event should be one line in the file with each entry comma separated.  You can use the json format if needed.  That is, make a list for each event that contains 100 lists/tuples of these five properties and then write that file to disk.
<br>