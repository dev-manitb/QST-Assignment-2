# AI Usage Attribution

**Primary Tool:** Gemini (Google)

**Workflow Overview:**
This project utilized an AI-assisted development workflow. Large Language Models were leveraged for code scaffolding, syntax debugging, and documentation structure, allowing for a focus on architectural decisions and physical verification.

**Specific Usage:**
1.  **Code Scaffolding (Track 2):**
    Utilized AI to generate the initial PyTorch boilerplate for the MLP architecture. This accelerated the implementation of the "Hardware-Centric" track within a unified Jupyter Notebook environment.

2.  **Error Resolution:**
    Leveraged AI assistance to diagnose and resolve Windows-specific library conflicts (specifically `WinError 1114`) related to the PyTorch C++ redistributables.

3.  **Physics Compliance:**
    Consulted AI to verify the mathematical logic for the Cholesky decomposition constraint ($L L^\dagger$) to ensure the output density matrices strictly adhered to Hermitian and Positive Semi-Definite requirements.

**Verification Statement:**
All AI-generated code was manually reviewed, executed, and tested locally. The final performance metrics (Fidelity and Trace Distance) were validated against the assignment's expected baselines to confirm the model's physical correctness before submission.