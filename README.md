# dicom-samples

Set of sample dicom study zip files.

## Files

One zip per study, named `<kind>-<images>.zip`: the kind of study (lowercase letters,
digits and dashes; the modality first, then the body part: `mr-knee`, `tk-head`,
`rtg-chest`) and the number of images in it, so the big ones are easy to tell apart
(`mr-knee-135.zip` is a knee MR of 135 images). Inside, plain DICOM Part 10 files in any
directory layout, one image per file.

The files are **Explicit VR Little Endian, uncompressed** (transfer syntax
`1.2.840.10008.1.2.1`): what dcm4chee exports as "uncompressed", what dcmtk's `dcmdjpeg`
makes of a compressed study. Patient names and identifiers are sample data.

## Releases

Every push to `main` publishes a release (`.github/workflows/release.yml`): the zips as
they are, and `dicom-samples.tar.gz` with all of them plus a `RELEASE` file naming the
version. Tags count the commits (`v12`, `v13`, ...). The newest is always at

```
https://github.com/meddo/dicom-samples/releases/latest/download/dicom-samples.tar.gz
```

and a single study at `.../releases/latest/download/mr-knee-135.zip`.

## Adding a study

The zips are Git LFS objects (`.gitattributes`): `git lfs install` once on the machine,
then `git add` as usual. Push to `main` and the release follows.
