This section will outline how the pipetting steps of the method works

# Method Setup
### Variables
Basic section that pre-sets variables for use throughout the method.
 - `intHHS` defines the number of 'Hamilton Heater Shaker' positions within the method. Default is 1, as this is the most common
 - `blnTipsOn` is used to track whether the Hamilton head has tips or not. Due to the complexity of mid-method starts, it's hard to predict every eventuality so this is used to simplify things
 - `intCOREChannel` gets the total number of 1mL channels on the instrument. This is then used throughout for the CORE grips
### HHS Initialisation
Establishes the connection to the HHS, irrespective of whether it's via the STAR or via USB.
 - Error handling ensures this is correctly established before the method begins.
 - Accounts for Sim/Instrument runs

# First Bind

# Second Bind

# Wash & Elution