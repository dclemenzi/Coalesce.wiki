## Current Epoch 

     date +%s -d"now"

## Read File Content

    last_epoch=$(<"${path}/last_epoch.nagios")

## Example (Using Curl to verify endpoints)

<pre>

GREEN='\033[0;31m'
RED='\033[0;32m'
NC='\033[0m'

OK=${GREEN}[OK]${NC}
FAILED=${RED}[FAILED]${NC}

endpoints=(value1 value2 ...)
url=url

function runcheck {
    content=$(curl -k $1)
    shift
    endpoints=("${@}")

    for endpoint in "${endpoints[@]}"
    do 
        if (grep -q $endpoint <<< $content)
        then 
            printf "${OK} $endpoint\r\n"
        else
            printf "${FAILED} $endpoint\r\n"
        fi
    done
}

runcheck ${url} "${endpoints[@]}"
</pre>