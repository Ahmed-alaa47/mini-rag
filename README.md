# mini-rag

## Requirements 

-python 3.11 

## Installation

pip install -r requirments.txt

## setup environment variables 

copy .env.example -> .env
set your environment variables in the '.env' file.

## Run FastAPI server 
uvicorn main:app --reload --host 0.0.0.0 --port 5000