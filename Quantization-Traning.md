# Quantization
The project makes it possible to get a trained statically or dynamically quantized model.


## Dynamic quantization 
To obtain a dynamically quantized model, it is necessary to transfer the already trained model  to the script [ dynamic_quantization.py ](https://github.com/WEBSTERMASTER777/TripletRecognitionSystem/blob/master/dynamic_quantization.py) with [config file](https://github.com/WEBSTERMASTER777/TripletRecognitionSystem/blob/master/config/trace_parameters.yaml) ([see how get trained model](https://colab.research.google.com/drive/1YhVJfTeCBbMov1Lo_V6XyzMnXP8rraPJ)). After executing the program, the dynamically compressed model will be saved as **qmodel.pt**.

```console
python dynamic_quantization.py
```

## Static quantization

```console
python dynamic_quantization.py
```
