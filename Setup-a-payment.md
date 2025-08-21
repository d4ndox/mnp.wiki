To set up a payment using mnp, you have several options based on your specific requirements:

## 1. Simple Transfer (No Payment ID):

For simple transfers, such as donations or general payments, you can create a new subaddress and provide it to the payer.

### **Create a New Subaddress:**
```bash
$ mnp-payment --newaddr
Bdxcxb5WkE84HuNyzoZvTPincGgPkZFXKfeQkpwSHew1cWwNcBXN4bY9YXY9dAHfibRBCrX92JwzmASMXsfrRnQqMo3ubLB
```
This command generates a new Monero subaddress, providing enhanced privacy and security for receiving payments (recommended).

### **List All Subaddresses:**
To list all existing subaddresses along with their indices, you can use:
```bash
$ mnp-payment --list
0 "A13iyF9bN7ReDPWW7FZoqd1Nwvhfh2UbAMBR4UeGPi1aWpERgmE3ChMeJZJ2RnkMueHdL7XXwdkQJ5As8XRhTKAhSwjahXd"
1 "Bdxcxb5WkE84HuNyzoZvTPincGgPkZFXKfeQkpwSHew1cWwNcBXN4bY9YXY9dAHfibRBCrX92JwzmASMXsfrRnQqMo3ubLB"
```
This command lists all subaddresses associated with your Monero wallet, including the primary address (0).

### **Select a Specific Subaddress:**
If you prefer to specify a particular subaddress, you can do so by providing its index:
```bash
$ mnp-payment --subaddr 1
Bdxcxb5WkE84HuNyzoZvTPincGgPkZFXKfeQkpwSHew1cWwNcBXN4bY9YXY9dAHfibRBCrX92JwzmASMXsfrRnQqMo3ubLB
```
This command selects the subaddress at index 1 for receiving payments.

#### **Add an Amount:**
After selecting a subaddress, you can specify the payment amount in piconero (the smallest unit of Monero):
```bash
$ mnp-payment --subaddr 1 --amount 650000
monero:Bdxcxb5WkE84HuNyzoZvTPincGgPkZFXKfeQkpwSHew1cWwNcBXN4bY9YXY9dAHfibRBCrX92JwzmASMXsfrRnQqMo3ubLB?tx_amount=0.000000650000
```
This command prepares a payment with the specified amount and returns a Monero URI string, which can be provided to the payer.0

## 2. Including a Payment ID (For Matching Orders):

In scenarios where matching orders to payments is essential, such as retail transactions or invoicing. Occasionally, there are government requirements and tax regulations that stipulate that every invoice must have an incremental number. This can be ensured with a Payment ID. It simply needs to be converted into a HEX value. An integrated address with a payment ID can be created. However, in the example below, a random hexadecimal number is used. (^⁻Simple Transfer is recommended, when you have a choice)

### **Generate a Payment ID:**
Generate a unique 16-hex character payment ID using tools like OpenSSL:
```bash
# Create a random paymentid (16 hex character)
$ mypaymentId=$(openssl rand -hex 8)
$ echo $mypaymentId
e02c381aa2227436
```
This command generates a random 16-hex character payment ID.

### **Create an Integrated Address:**
Use the generated payment ID to create an integrated address, combining it with your primary address:
```bash
# Create an integrated address.
$ echo $mypaymentId | mnp-payment
AAkPz3y5yNweDPWW7FZoqd1 ... 5kqxkfnou78gMMeg
```
This command generates an integrated address with the provided payment ID, enabling efficient tracking of payments.

#### **Add an Amount (Optional):**
If a specific amount needs to be included in the payment, you can do so using the **```--amount```** option:
```bash
 $ echo $mypayment | mnp-payment --amount 50000
monero:AAkPz3y5yNweDPWW7FZoqd1Nwvhfh2UbAMBR4UeGPi1aWpERgmE3ChMeJZJ2RnkMueHdL7XXwdkQJ5As8XRhTKAhfT5kqxkfnou78gMMeg?tx_amount=0.000000050000
```
This command sets the payment amount and returns a Monero URI string for inclusion in invoices or payment requests.

## 3. Create a QR-Code (For Customer Convenience):
To facilitate easy payment by customers using mobile Monero wallets, you can generate a QR code from the payment URI.

### **Install QR Code Generator:**
Ensure you have a QR code generator installed on your system. You can install qrencode using:
```bash
sudo apt-get install qrencode
```
### **Generate QR Code:**
Use qrencode to generate a QR code from the Monero URI string:
```bash
mnp-payment --subaddr 1 | tr -d '\n' | qrencode -t UTF8
```
Monerujo has some problems with \n terminated strings, so it is better to remove them.

These methods provide flexible options for setting up payments using mnp. Every output of ```mnp-payment``` can be used to create an QR-Code. 
