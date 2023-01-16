# Requirements:
* Vivado within $PATH (recommended: Vivado v.2021.1)
* XSIM within $PATH
* Minimum Go 1.17
# Setup and Run
1. Clone Approxy Repository:
```
git clone git@github.com:RickvanLoo/Approxy.git
```
2. Optional: Checkout branch (v0.1.0 = MSc Version, v0.2.0 = Some changes, added documentation) 
```
cd Approxy
git checkout v0.2.0
```
3. Edit and save main.go
4. `go build`
5. `./Approxy`

# Creating an Approxy Run
Recommended is for each Approxy Run to create a new function within either a new file or within main.go, i.e.
```go
func WikiExample() {
    // Here goes code
}
```

For this example, an Approxy Run is created. This Run can be used to analyze multiple multipliers, for this example only one is being investigated.
```go
func WikiExample() {
    Run := Viv.StartRun(ReportPath, OutputPath, "WikiExample")
    Run.ClearData()
}
```
### VHDL Generation
We are gonna analyze a 4-bit Recursive Multiplier using four 2-bit multipliers, twice M1 and twice M2. M1, M2, M3 and M4 are available globally.
These smaller multipliers are added into an size 4 array `[4]VHDL.VHDLEntityMultiplier`, the following indices explain which multiplier is used for which input bits
```go
// LUTArray[0] = AH*BH
// LUTArray[1] = AH*BL
// LUTArray[2] = AL*BH
// LUTArray[3] = AL*BL
``` 
Futhermore we generate testing data and the VHDL file in the OutputPath (Globally defined):
```go
Rec1122 := VHDL.NewRecursive4("Rec1122", [4]VHDL.VHDLEntityMultiplier{M1, M1, M2, M2})
Rec1122.GenerateTestData(OutputPath)
Rec1122.GenerateVHDL(OutputPath)
```
### (Optional) Verification

Optionally we can verify the generated VHDL file to the generated testing data. This is being done by XSIM. This verification can be important, given that the templates used for Approxy are not checked in any other way. If the verification fails, it means that the generated VHDL output file has different behavior than the generated testing data and requires debugging.
The following code:
* Creates a XSIM object within Approxy for `Rec1122`
* Sets the template to the default one for single multipliers
* `Exec()` creates the testbench, and lets XSIM process this testbench
* The XSIM report is being parsed, on fail Approxy does not continue executing

```go
verify := Viv.CreateXSIM(OutputPath, "Verify", Rec1122.GenerateVHDLEntityArray())
verify.SetTemplateMultiplier()
verify.Exec()

err := Viv.ParseXSIMReport(OutputPath, Rec1122)
if err != nil {
    log.Fatalln(err)
}
```

### Scaling
One 4-bit multiplier will not produce any interesting results. Besides that it is questionable how accurate results are for analyzing such a small design, Vivado will simply produce a result of 0W for power estimations. The Scaler model can simply increase the amount of multipliers that will be independently implemented. This code will implement 1000 `Rec1122` multipliers
```go
Rec1122scaler := VHDL.New2DScaler(Rec1122, 1000)
Rec1122scaler.GenerateTestData(OutputPath)
Rec1122scaler.GenerateVHDL(OutputPath)
```


