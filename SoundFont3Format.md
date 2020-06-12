# RFC: Description of the SoundFont 3 Format

The SoundFont 3 format (SF3) is an unofficial extension of the SoundFont 2
format (SF2). It was originally created by Werner Schweer for
[MuseScore](https://musescore.org) with the aim of reducing the file size of
their bundled Soundfont(s) by enabling support for Ogg Vorbis compressed
samples.

Support for SF3 has since been incorporated into many other SoundFont software
packages, for example Polyphone, Swami, Qsynth, FluidSynth and other software
synthesizers. As there was no official specification available, the inner workings
and output of the sf3convert utility from
[musescore/sftools](https://github.com/musescore/sftools) can be seen as the
most official source of truth regarding this format.

This RFC is meant to be the start of an "official unofficial" specification of
the SF3 format and the basis for further expansion (like adding additional encoder
support, e.g. FLAC or Opus).

Comments, suggestions and any other feedback is very welcome!

Please note: This document only explains the differences of SF3 compared to the [official SF2 specification](http://freepats.zenvoid.org/sf2/sfspec24.pdf). It
assumes that the reader is familiar with the SoundFont 2 file structure.


## File identification

SF3 files use major version 3 in the *ifil sub-chunk*:
```
sfVersionTag.wMajor = 3;
```

## Individually compressed samples

All samples in an SF3 file MUST BE Ogg Vorbis compressed, there is no support
for mixing uncompressed (SF2) and compressed (SF3) samples.  Only single
channel (mono) 16-bit sample data is supported.

Each sample is compressed individually by the Ogg Vorbis encoder. The resulting
byte streams of all encoded samples are written to the SMPL sub-chunk, where
SF2 normally stores the uncompressed 16-bit sample words.

The SM24 sub-chunk used in SF2 to store the lower byte of 24-bit samples is
unused and left empty.

As the SMPL sub-chunk can only contain compressed byte streams, there is no
need to add the minimum 46 zero-valued sample data points required after each sample in
a SF2 file.

The length of the SMPL sub-chunk is no longer required to be a multiple of two.


## Changed interpretation of sample data index fields in SHDR

The interpretation of the four sample data index fields (dwStart, dwEnd,
dwStartloop and dwEndloop) in the SHDR sub-chunk is changed:

`dwStart` and `dwEnd` now point to the first and last byte of the compressed
byte stream relative to the beginning of the SMPL sub-chunk. Please note the
change of semantics here: where SF2 used these fields as word indices, SF3
treats them as byte indices instead. And `dwEnd` now points to the last byte in
the compressed data stream, not to the first zero-value sample data point after
the sample data as in SF2.
  
`dwStartloop` and `dwEndloop` now specify loop points relative to the start of
the individual uncompressed sample data, in sample data points (words).


## Additional flag for sfSampleType field in SHDR

Bit 4 of the sfSampleType field is used to indicate an Ogg Vorbis compressed sample. All
Ogg Vorbis compressed samples MUST have this bit set in the sfSampleType field of the SHDR:
```
sfSampleType |= 0x10;
```


## Sample Links are not supported

SF3 files do not contain sample link information in SHDR (wSampleLink left at 0).
