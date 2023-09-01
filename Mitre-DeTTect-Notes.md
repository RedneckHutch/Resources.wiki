Building the image yourself
1. Clone the GitHub repository: ```git clone https://github.com/rabobank-cdc/DeTTECT```
2. Go into the DeTT&CT directory: ```cd DeTTECT```
3. Build the Docker image: ```docker build -t dettect . (this can take a while)```

Generating json for groups:
```python3 dettect.py g -g input/Sus-PS-Script.yaml```

Generating Json from data sources: 
```python3 dettect.py ds -fd input/data-source-sample.yaml -l --health```