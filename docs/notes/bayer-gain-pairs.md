# Apply white balance in pairs on Bayer rows

The Bayer check in `rcd::is_bayer` gives the repetition we need.
Look up the four gains in the pattern as shifted by the sensor crop.
Each row takes one pair of gains, starting over at the first column
even after an odd width. An unpaired sample takes the first gain.

The work inside the loop is two independent multiplications. Each
sample gets the same single multiply as before. X-Trans and other
layouts keep the per-site lookup. The test compares the bits against
that lookup for all four Bayer phases and two wider patterns.
