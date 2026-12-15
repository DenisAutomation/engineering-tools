# Engineering Tools

## 4–20 mA scaling · Conversão linear

Python 3 example for a simulated transmitter. Values outside the nominal range raise an error.

Exemplo para transmissor simulado de 0 a 200 A. Valores fora da faixa nominal geram erro.

```python
def scale_ma(ma, low, high):
    if not 4 <= ma <= 20:
        raise ValueError("Outside nominal range / Fora da faixa nominal")
    return low + (ma - 4) * (high - low) / 16

assert scale_ma(4, 0, 200) == 0
assert scale_ma(12, 0, 200) == 100
assert scale_ma(20, 0, 200) == 200
```

Use the calibrated range of the transmitter. Ajuste os limites de acordo com a escala do transmissor.
