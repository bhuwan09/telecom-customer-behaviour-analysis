# Package validation

- Both notebook schemas validated with nbformat; Python code cells parsed after excluding IPython magic lines. Source cells unchanged; outputs and metadata removed.
- Both original and public ZIP archives passed CRC checks. Retained members are byte-identical to originals; exclusions listed in manifest.
- Original data SHA-256 matches both recorded configurations; original FULL SHA-256 matches TEST configuration.
- Original FULL SHA-256: `64e1afbd45b1fada72c98701399f0aedbd550917df07d493b88181a8fedaa2a9`
- Original TEST SHA-256: `8bd06a03097a5553d6a331aaa7f41efbeaf1db8adedaf1ac93f809be4d5407ea`
- Original data SHA-256: `c4257c5c37753634de3e85635e6c4c625022386abfb9a3e590a166a104f4b4eb`
- Original TEST log: 34 checks, 1 failure(s). Metric comparisons: 14910; maximum absolute difference 1.92301939927e-08.
- No live Colab run, dependency installation, public repository creation or external accessibility test was performed during packaging.
