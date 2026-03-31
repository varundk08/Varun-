#!/bin/bash

echo "dear"

echo " creating file sandeep.txt"
touch sandeep.txt

echo "Writing to file"
echo "computer science 4th sem" > CSE.txt

echo "Reading FIle"
cat CSE.txt

echo "give execute permission to file"
chmod +x CSE.txt

echo "Current file permissions:"
ls -l CSE.txt

echo "completed"
