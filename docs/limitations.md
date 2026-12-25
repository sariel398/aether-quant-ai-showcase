# Known Limitations

1. **Personal Experimental Platform:** Aether Quant AI is a personal engineering and quantitative research platform; it does not execute real brokerage orders or provide regulated investment advice.
2. **External Data Connectors:** Paid or key-gated external providers (Logo.dev, FRED, SEC EDGAR, IBKR) are configurable and disabled unless explicitly authorized.
3. **Hardware-Dependent Tests:** `3` MLX/real-voice hardware tests are deselected on headless/non-M2 CI runners.
4. **CI Runner Queue:** In CI run `51343121972`, Linux jobs (`Backend`, `Frontend`, `Secret Guard`) passed while the macOS Swift job was cancelled in the GitHub runner queue (`swift test` `6/6` passed locally on Apple Silicon).
