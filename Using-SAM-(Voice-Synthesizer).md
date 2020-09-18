#FujiNet contains a built in S.A.M. speech synthesizer that is available on printer port P4:.

## Open a channel to P4:

You can use it by opening a channel to it, e.g. in BASIC:

```
OPEN #1,8,0,"P4:"
```

## Ask him to say Hello!

By printing text to this channel, just as a printer, SAM will recite the output to your audio speaker.

```
PRINT #1;"HELLO!"
```

## Defaults

By default, SAM runs with the following parameters

| Setting | value |
|---      |---
| Phoneme Mode | OFF   |
| Sing Mode    | OFF   |
| Speed        | 72    |
| Pitch        | 64    |
| Throat       | 128   |
| Mouth        | 128   |

These can be re-called at any time by sending a CTRL-R as part of the print stream, e.g.

![? #1;CHR$(12)](https://i.imgur.com/TWRQIgL.png)

## Commands

Six commands can be sent to SAM at any point during the data stream by entering a control character, and if needed, a parameter. Both the control character and the parameter must be separated by white spaces.

The following set of control characters sets a very alien voice:

![](https://i.imgur.com/aR784cc.png)

### Phoneme Mode.

Using **CTRL-P** in a print stream sets phoneme mode. This allows for much greater control over speech output by not only specifying the specific sounds to use for each utterance, but it also allows you to specify the inflection of each utterance for a greater degree of lifelike speech.

To get back to the default RECITER text to speech mode, use the RESET command (**CTRL-R**).

A list of phonemes, and common words and their phonemes is provided below.

### Sing Mode

Using **CTRL-G** in a print stream turns on sing mode, which alters the transitions between phonemes and removes some of them, to give the illusion of singing. It is best to experiment with this mode in various combinations of phonetic mode to understand what is possible. By default, sing mode is OFF.

### Speed (1-256)

Using **CTRL-S** in a print stream sets the speed of successive utterances. Larger values mean slower speech.

| Value   | Description
|---      |---
| 0-20	  | impractical
| 20-40	  | very fast
| 40-60	  | fast
| 60-70	  | fast conversational
| 70-75	  | normal conversational
| 75-90	  | narrative
| 90-100  | slow
| 100-225 | very slow

SAM's default value is 72.

### Pitch (1-256)

Using **CTRL-I** in a print stream sets the overall pitch of successive utterances. Larger values mean a lower overall pitch.

| Value    | Description
|---       |---
| 00-20    | impractical
| 20-30    | very high
| 30-40    | high
| 40-50    | high normal
| 50-70    | normal
| 70-80	   | low normal
| 80-90	   | low
| 90-255   | very low

### Mouth

Using **CTRL-M** in a print stream sets the mouth value, that is, the overall intensity of fricative and plosive transitions in each utterance. Higher values increase this intensity.

### Throat

Using **CTRL-T** in a print stream sets the throat value, that is, the overall intensity of formants between transitions, most notably heard in vowel sounds, Higher values increase this intensity.

### Examples

| DESCRIPTION          | SPEED     | PITCH     | THROAT    | MOUTH
|---                   |---        |---        |---        |---
| Elf                  | 72        | 64        | 110       | 160
| Little Robot         | 92        | 60        | 190       | 190
| Stuffy Guy           | 82        | 72        | 110       | 105
| Little Old Lady      | 82        | 32        | 145       | 145
| Extra-Terrestrial    | 100       | 64        | 150       | 200
| SAM                  | 72        | 64        | 128       | 128

## More About Phoneme Mode

S.A.M. is equipped with a version of the easy-to-learn, very readable International Phonetic Alphabet. There are about fifty phonemes which will let you spell all the words in English. Some sounds from foreign languages are not available in the system at this time.

Why use the phonetic system? There are two compelling reasons. 1.) In the phonetic system, all the words will be pronounced correctly; and 2.) You can put inflection into the speech however and wherever you want it.

If you have already tried the RECITER text-to-speech program, you know that it does a fair job of pronouncing English words. However, it does make mistakes. Some words sound a little strange and others are difficult to understand. The reasons for this are not hard to understand. English is a language of exceptions rather than rules; words that are spelled alike are pronounced differently ("have" vs. "gave"). A rule system like RECITER cannot pronounce all words correctly unless it stores an enormous dictionary that takes up vast amounts of memory. But the second flaw in text-to-speech conversion is more serious. Such a rule system cannot decide where the stress belongs in what is being said. The phonetic system in S.A.M., on the other hand, allows you to decide where to accent syllables within a word and where to stress words within a sentence.

So it is clear that the preferred way to make S.A.M. speak is with the phonetic alphabet. But how hard is it to use? It's really easier than writing in English because you don't have to know how to spell! You only have to know how to say the word in order to spell it phonetically.

Here is the complete list of phonemes, each presented with a sample word containing its sound. Note that there are many vowels, which is why they are all indicated by two letters rather than one.

The phonemes are classified into two categories: vowels and consonants. Among the vowels are the simple vowel sounds such as the "i" in "sit", the "o" in "slot", and the "a" in "hat". These vowels do not change their quality throughout their duration. There are also vowels called diphthongs such as the "i" in "site", the "o" in "slow", and the "a" in "hate", as well as the "oi" in "oil" and the "ow" in "how". These vowels start with one sound and end with another (e.g. "oi" glides from an "oh" sound to an "ee" sound).

The consonants are also divided into two groups: voiced and unvoiced. The voiced consonants require you to use your vocal chords to produce the sound. Such sounds as "b". "I", "n", and "z" sounds fall into this category. The unvoiced consonants, on the other hand, are produced entirely by rushing air and include such sounds as the "p", "t", "h", and "sh" sounds.

### Phonetic Alphabet

#### Vowels

| PHONEME | Example |
|---      |---
| IY      | f**ee**t
| IH      | p**i**n
| EH      | b**e**g
| AE      | S**a**m
| AA      | p**o**t
| AH      | b**u**dget
| AO      | t**a**lk
| OH      | c**o**ne
| UH      | b**oo**k
| UX      | l**oo**t
| ER      | b**i**rd
| AX      | g**a**llon
| IX      | d**i**git

#### Dipthongs
| PHONEME | Example
|---      |---
| EY      | made
| AY      | high
| OY      | boy
| AW      | how
| OW      | slow
| UW      | crew

#### Voiced Consonants

| PHONEME | Example
|---      |---
| R       | **r**ed
| L       | a**ll**ow
| W       | a**w**ay
| WH      | **wh**ale
| Y       | **y**ou
| M       | Sa**m**
| N       | ma**n**
| NX      | so**ng**
| B       | **b**ad
| D       | **d**og
| G       | a**g**ain
| J       | **j**u**dg**e
| Z       | **z**oo
| ZH      | plea**s**ure
| V       | se**v**en
| DH      | **t**hen

#### Unvoiced Consonants

| PHONEME | Example
|---      |---
| S       | **S**am
| SH      | fi**sh**
| F       | **f**ish
| TH      | **th**in
| P       | **p**oke
| T       | **t**alk
| K       | ca**k**e
| CH      | spee**ch**
| /H      | a**h**ead 

#### Special Phonemes

| PHONEME | Example
|---      |---
| UL      | sett**le** (= AXL)
| UM      | astron**om**y (= AXM)
| UN      | functi**on** (= ASN)
| Q       | kitt-en (glottal stop)

**NOTE:** The symbol for the 'H' sound is **/H**. A glottal stop is a forced stoppage of sound.

On the phoneme chart, you will notice six phonemes -- YX, WX, RX, LX, /X, and DX -- which are described as being used by S.A.M.'s rule system. However, they have been provided with letter codes so that you may experiment with these special sounds directly. YX and WX are weaker versions of Y and W. RX and LX are smooth gliding versions of R and L. /X is the "h" sound in "who", and DX is the quick flap of the tongue on the upper palate as in the word "pity".

We are now ready to transcribe ordinary speech into its phonetic representation. Let's use the following sentence as an example:

I do my calculations on the computer.

The first step is to say each word aloud and decide how many syllables are in the word. a syllable has one vowel phoneme and its associated consonants (if any). We then identify the proper vowel phoneme by comparing its sound to lhe sounds listed in the table, and do the same for the consonants. The resultant combination of phonemes is the phonetic representation of the syllable. We do this for each syllable in a word.

In our example. the first word -- "I" -- is a single phoneme, the diphthong "AY". The next word -- "do" -- is a single syllable comprised of the diphthong "UW" preceded by the voiced consonant "D". The phonetic spelling is therefore "DUW". Similarly. the third word -- "my" -- again uses the "AY" sound, this time preceded by an "M", resulting in "MAY".

The word "calculations" has four syllables. The first syllable transcribes as "KAEL". The "c" sound is pronounced as "k". unlike the "s" pronunciation in a word like "cell" (notice there is no "C" in the phoneme table). The next syllable -- "cu" -- transcribes as "KYUW". Note here that the "Y" sound prevents this syllable from being pronounced as "coo". The third syllable comes out as "LEY", and the fourth becomes "SHAXNZ". This word ends with a voiced sound "7" and notthe hissy"S" sound as in "list". You will rapidly discover that many words contain the phonetic combinations "AXL". "AXM". and "AXN". To enhance the readability of the phonetic spelling, the special symbols "UL". "UM", and "UN" can be substituted for these combinations. The "tions" syllable is now written as "SHUNZ". So, "calculations" becomes "KAELKYUWLEYSHUNZ".

The next word "on" becomes "AAN", and "the" becomes "DHAX". By the way. if the word "the" precedes a word beginning with a vowel, it gets pronounced "thee" and is spelled "DHIY". You should also notice that the "th" letter combination has two phonetic representations: unvoiced (TH) as in "thin", or voiced (DH) as in "the".

By now. the steps used in getting from "computer" to "KUMPYUWTER" should already be obvious. Try it.

Once you get used to the phonetic system, it will seem very easy and obvious. Initially, there will be some spellings that seem tricky (did you know that "adventure" has a "CH" in it?). However,the rule is always to write the word the way you say it, not the way you spell it.

To help you learn the system fast, we have provided an English-to-phonetic spelling dictionary of almost 1500 words. Many common words are in the dictionary; some unusual ones are in it as well. If you are really stuck on how to spell a word that isn't in the dictionary, think of another word that sounds like it and that one may be listed.

In any case, don't hesitate to experiment with the phonetic spelling system. Let your ears be your guide. This system is easy to learn, easy to use, easy to read, and you will be amazed at what you can do with it.


II. ADDING STRESS TO S.A.M.'S SPEECH

In the phonetic mode, S.A.M. is capable of speaking with a great deal of inflection and emphasis. This gives a much more natural and understandable quality to the speech than is otherwise possible.

The stress system for S.A.M. is particularly easy to use. There are eight stress markers that can be used simply by inserting a number (1-8) after the vowel to be stressed. For example. the monotonic pronunciation of the word "hello" produced by the phonetic spelling "/HEHLOW" becomes a much friendlier sounding greeting when spelled "/HEH3LOW".

Why do you have to put in the stress markers? Simply because they can go anywhere and S.A.M. has no way of knowing where you want them to go. The following simple example will demonstrate this point to you. Use the SAYIT program on your S.A.M. disk to hear the following sample phrases.

We will have S.A.M. say

"Why should I walk to the store?"

in a number of different ways.

1. WAY2 SHUH7D AY WAO5K TUX DHAH STOH5R.
(You want a reason to do it.)

2. WAY7 SHUH2D AY WAO7K TUX DHAH STOH5R.
(You are reluctant to go.)

3. WAY5 SHUH7D AY2 WAO7K TUX DHAH STOHR.
(You want someone else to do it.)

4. WAY5 SHUHD AY7 WAO2K TUX7 DHAH STOHR.
(You'd rather drive.)

5. WAY5 SHUHD AY WAO5K TUX DHAH STOH2OH7R.
(You want to walk somewhere else.)

Each of these stress examples has a slightly different meaning, even though the words are all the same. Stress markers give you the ability to let S.A.M. be expressive.

What do the stress markers do? The number you type tells S.A.M.to raise (or lower) his pitch and elongate the associated vowel sound.

The number system works like this:
   1 = very emotional stress
   2 = very emphatic stress
   3 = rather strong stress
   4 = ordinary stress
   5 = light stress
   6 = neutral (no pitch change) stress
   7 = pitch-dropping stress
   8 = extreme pitch-dropping stress

When should you use each of these? It all depends on how you want S.A.M. to sound. Say the words to yourself as expressively as you can and see where your voice rises and falls. Remember, the smaller the number, the more extreme the emphasis will be. Also, the stress markers will help get difficult words pronounced correctly. If some syllable is not enunciated sufficiently, put in a neutral stress marker.

A general rule is that the most important word or words in a sentence get the most stress and the rest of the words get little or no stress. However, words of more than one syllable should have stress marked on their accented syllables (most dictionaries show which these are if you are uncertain).

We will now assign stresses to our first example sentence about doing calculations on the computer. The first word "AY" is usually an important word (can you think of anyone more important?). We will write it as "AY4", assigning ordinary stress. "DUW", the only verb, is also important. We'll try "DUW4". "MAY" isn't very strong (unless you want to draw attention to it) and it is a single syllable. so we will leave it alone. "KAELKYUWLEYSHUNZ" is polysyllabic so we must identify the accented syllables. It is also the most important word in the sentence so it will have the strongest stress. "LEY" has the primary stress and "KAEL" receives the secondary stress. so we will write "KAE4LKYUWLEY3SHUNZ". "AAN" and "DHAX" are short, unstressed words. "KUMPYUWTER" has a single accent on "PYUW" and gets written "KUMPYUW4TER". So. our original sentence gets written

```
AY4 DUW4 MAY KAE4LKYUWLEY3SHUNZ AAN DHAH KUMPYUW4TER.
```

How about really unusual stress? When you place extraordinary emphasis on a word, you do so by elongating its vowel sounds. S.A.M. can do the same thing. For example, a call for help can become "/HEH5EH4EH3EH2EH2EH3EH4EH5EHLP." You can always do this with the ordinary vowel sounds, but be careful with the diphthongs. They are complex sounds and if you repeat them, they will not do what you want (e.g. "OYOYOYOYOYOY" sounds just like it reads in English). To extend the diphthong sounds, you need to break them into component parts. So "OY" can be extended with "OHOHIYIYIY", and "AY" can be extended with "AAAAIYIYIY". You should experiment to find out just what you can do.

Unlike many other speech synthesis systems, S.A.M. allows you to control consonant stresses directly. This is usually done to produce a special tonal pattern in a word. Sometimes you might want a pitch rise on the final phoneme occurring just before a comma. For example, try typing: "AY4 YUWZ SAE5M3, AE4ND RIYSAY4TER." Notice how the pitch rises on the "M". It is never necessary to specify stress for a consonant occurring immediately before a stressed vowel. This is handled automatically.

Try to become familiar with the stress marker system. It makes all the difference between an ordinary speech synthesizer and the very expressive S.A.M.