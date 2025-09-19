
# Getting the Project Down
```matlab
Fs = 14800 %sampling rate
```

```matlabTextOutput
Fs = 14800
```

```matlab
duration = 1.0; 
t = 0:1/Fs:duration % time coefficient
```

```matlabTextOutput
t = 1x14801

0    0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  0.…  

```

```matlab

f = 420; %frequency
note = sin(2*pi*f*t); %sine wave
sound(note, Fs); %sound function

% Different Frequencies
f1 = 440;
f2 = 494;
f3 = 523;

%Notes
note1 = sin(2*pi*f1*t);
note2 = sin(2*pi*f2*t);
note3 = sin(2*pi*f3*t);

% Notes Added to Form Chords
chord = note1 + note2 + note3;
chord = chord / max(abs(chord));

sound(chord, Fs);

frequencies = [440 493 329.63 293.66 196 164.81];
melody = [];
% Loop 
for k = 1:length(frequencies)
    f = frequencies(k);
    note = sin(2*pi*f*t);
    melody = [melody note];
end
% Meolodic Sound
melody = melody / max(abs(melody));
sound(melody, Fs); 
```
