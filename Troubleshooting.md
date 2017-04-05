# Troubleshooting

## LFLF / CRLF

Switching between Linux and Windows and be problematic with line endings. This useful command will recursively convert all files to use CRLF (Windows):

<pre-formatted>
    find . type f -exec unix2dos {} \;
</pre-formatted>


