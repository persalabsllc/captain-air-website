# Captain Air website

Static product site for Captain Air. The studio tour includes cropped, desk-tested Windows screens from WXNR-LP. The homepage introduces planned trials and licenses. The DJ portal at `/dj/` describes the upcoming hosted service and does not collect credentials.

## Local preview

From this directory, run `python3 -m http.server 8080` and open `http://localhost:8080/`. No build or external dependencies are required.

## Deploy

Import this repository into a Vercel project with the Other preset and repository root as its root directory. The included configuration serves the static files. Add the station's chosen public product domain after verifying ownership. Keep the Windows application, station data, and license files outside this repository.
