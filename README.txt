README
(for DualSPHysics v5.4)
File list
fbw1.stl / fpv1.stl / fpv2.stl / fpv3.stl / fpv4.stl / fbw2.stl
Geometry model files ready for import into the DualSPHysics pre-processor.
CasePistonDampingAdvALE_Def.xml
Model-setup and run-time parameter file that fully defines the piston-damping ALE case.
wCasePistonDampingAdvALE_win64_GPU.bat
One-click Windows 64-bit launcher with GPU acceleration enabled; simply double-click to start the simulation.
Quick-start
① Copy the entire folder to
X:\DualSPHysics_v5.4\examples
(X can be any drive letter; the path must match exactly).
② Make sure an NVIDIA GPU driver and CUDA toolkit are installed (CUDA ≥ 11.0 recommended).
③ Double-click wCasePistonDampingAdvALE_win64_GPU.bat; the script will automatically invoke the GPU build of DualSPHysics to perform pre-processing, computation and post-processing.
④ When finished, results are saved in the results/ sub-folder and can be visualised with ParaView or DualSPHysics built-in tools.
Notes
NVIDIA GPU is mandatory; for AMD or integrated graphics switch to the CPU version and edit the script accordingly.
Paths or filenames containing non-ASCII characters or spaces may cause failures.
Temporarily disable anti-virus or whitelist the .bat file to prevent it from being blocked.