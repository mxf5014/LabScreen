# SNIPE-IT Asset Counter

An interactive Python script that integrates with the SNIPE-IT API to count assets matching user-specified criteria.

## Features

- **Interactive prompts** for Category and Status selection
- **Optional listing** of all available categories and statuses from your SNIPE-IT instance
- **"All" status option** to see breakdown of all statuses within a category
- **Checkout status breakdown** showing how many assets are checked out vs available
- **Detailed asset tables** with filtering options (checked out, available, or all assets)
- Connects to SNIPE-IT API using Bearer token authentication
- Efficiently filters assets by Category and Status using server-side API filtering
- Handles pagination automatically to retrieve all matching assets
- Provides comprehensive output including summary stats and detailed tables
- Robust error handling and user-friendly messages
- Optimized performance by filtering on the server rather than client-side

## Requirements

- Python 3.6 or higher
- `requests` and `python-dotenv` libraries
- Valid SNIPE-IT API token

## Installation

1. Clone or download this repository
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

### Using .env File (Recommended)

1. Copy the example environment file:
   ```bash
   cp env.example .env
   ```

2. Edit the `.env` file with your SNIPE-IT configuration:
   ```
   SNIPE_IT_URL=https://your-snipe-instance.com
   SNIPE_IT_TOKEN=your-api-token-here
   ```

**Important:** Never commit your `.env` file to version control. Add it to your `.gitignore` file.

## Getting Your API Token

1. Log into your SNIPE-IT instance
2. Click on your profile icon and go to "Account Settings"
3. Navigate to the "API Keys" tab
4. Click "Create New Token"
5. Provide a name for the token and save
6. Copy the generated token

## Usage

Run the script and follow the interactive prompts:

```bash
python snipe_asset_counter.py
```

The script will:
1. **Ask if you want to see available options**: You can view all categories and statuses in your SNIPE-IT instance
2. **Prompt for Category name**: e.g., "Sensor", "Laptop", "Desktop", "Server"
3. **Prompt for Status name**: e.g., "Working", "Deployed", "Ready to Deploy", "Broken", or **"All"** for status breakdown
4. **Show results**: Either specific status count with checkout breakdown, or complete status breakdown table
5. **Offer detailed listing**: Option to see a detailed table of matching assets (for specific status searches)

### Example Session

```
SNIPE-IT Asset Counter
==================================================
This script will count assets matching your specified criteria.

Would you like to see all available categories and statuses first? (y/N): y

Fetching available categories and statuses from SNIPE-IT...
--------------------------------------------------
📁 Available Categories:
   1. Desktop
   2. Laptop
   3. Server
   4. Phone
   5. Tablet
   6. Monitor
   7. Printer
   8. Sensor

🏷️  Available Status Labels:
   1. Ready to Deploy
   2. Deployed
   3. Working
   4. Broken
   5. Lost
   6. Archived
   7. Pending

==================================================
Enter the Category name to filter by (e.g., 'Sensor'): Sensor
Enter the Status name to filter by (e.g., 'Working') or 'All' for breakdown by status: Working

Searching for assets with Category 'Sensor' AND Status 'Working'...
--------------------------------------------------
Fetching categories and status labels...
Found Category 'Sensor' with ID: 15
Found Status 'Working' with ID: 2
Fetching assets with Category 'Sensor' AND Status 'Working'...
Retrieved 18 matching assets

Matching assets (Category: Sensor, Status: Working):
  1. Temperature Sensor A1 (Tag: SENSOR001, Serial: TS-2023-001) [Checked out to: John Doe]
  2. Humidity Sensor B2 (Tag: SENSOR002, Serial: HS-2023-002) [Available]
  3. Motion Detector C3 (Tag: SENSOR003, Serial: MD-2023-003) [Checked out to: Jane Smith]
  ... and 15 more

📊 Checkout Status Breakdown:
  🔒 Checked Out: 12
  ✅ Available:   6
  📋 Total:       18

==================================================
RESULT: 18 assets found with Category 'Sensor' AND Status 'Working'
  🔒 12 checked out
  ✅ 6 available
==================================================

Would you like a detailed list of Working Sensor assets? (y/N): y

Which assets would you like to see?
1. Checked out assets only
2. Available assets only
3. All assets (total)
Enter your choice (1-3): 1

🔒 Checked Out Sensor Assets (Status: Working)
===============================================
#   Name                           Asset Tag    Serial          Assigned To         
----------------------------------------------------------------------------------
1   Temperature Sensor A1          SENSOR001    TS-2023-001     John Doe           
2   Motion Detector C3             SENSOR003    MD-2023-003     Jane Smith         
3   Pressure Sensor D4             SENSOR004    PS-2023-004     Bob Johnson        
4   Light Sensor E5                SENSOR005    LS-2023-005     Alice Brown        
5   Sound Sensor F6                SENSOR006    SS-2023-006     Charlie Davis      
6   Humidity Sensor G7             SENSOR007    HS-2023-007     Diana Wilson       
7   Gas Sensor H8                  SENSOR008    GS-2023-008     Ethan Miller       
8   Vibration Sensor I9            SENSOR009    VS-2023-009     Fiona Garcia       
9   Temperature Sensor J10         SENSOR010    TS-2023-010     George Martinez    
10  Motion Detector K11            SENSOR011    MD-2023-011     Helen Rodriguez    
11  Pressure Sensor L12            SENSOR012    PS-2023-012     Ivan Thompson      
12  Light Sensor M13               SENSOR013    LS-2023-013     Julia Anderson     

Total: 12 assets
```

### Example Session with "All" Status

```
SNIPE-IT Asset Counter
==================================================
This script will count assets matching your specified criteria.

Would you like to see all available categories and statuses first? (y/N): n
Enter the Category name to filter by (e.g., 'Sensor'): Laptop
Enter the Status name to filter by (e.g., 'Working') or 'All' for breakdown by status: All

Analyzing all Laptop assets by status...
--------------------------------------------------
Fetching categories and status labels...
Found Category 'Laptop' with ID: 2
Fetching all Laptop assets and analyzing by status...
Retrieved 45 total Laptop assets

📊 Status Breakdown for Laptop Assets
============================================================
Status               Total    🔒 Out   ✅ Avail
------------------------------------------------------------
Deployed             28       28       0       
Ready to Deploy      12       0        12      
Working              3        2        1       
Broken               2        0        2       
------------------------------------------------------------
TOTAL                45       30       15      
============================================================
```

## Customization

The script is now fully interactive! You can:

1. **View available options**: Choose 'y' when prompted to see all categories and statuses in your SNIPE-IT instance
2. **Enter exact names**: Type the category and status names exactly as they appear in SNIPE-IT
3. **Use "All" for status**: Enter "All" as the status to see a breakdown of all statuses within a category
4. **Case-insensitive matching**: The script handles case differences automatically

**Common Use Cases:**
- `Category: Laptop, Status: Working` - Count working laptops
- `Category: Sensor, Status: All` - See breakdown of all sensor statuses
- `Category: Desktop, Status: Deployed` - Count deployed desktops

**Tip**: If you're unsure what categories or statuses exist in your system, always choose 'y' to list them first!

For programmatic usage, you can still call the `count_matching_assets()` function directly:

```python
count = count_matching_assets(api, category_name="Laptop", status_name="Deployed")
```

## Error Handling

The script includes comprehensive error handling for:
- Invalid API tokens
- Network connectivity issues
- Missing categories or statuses
- API rate limiting
- Malformed responses

## Troubleshooting

### Common Issues

1. **"SNIPE_IT_TOKEN not found in .env file"**
   - Make sure you've created a `.env` file with your configuration
   - Copy `env.example` to `.env` and fill in your values
   - Verify the token is correctly copied from SNIPE-IT

2. **"Category 'Sensor' not found"**
   - The script will list available categories
   - Check the exact spelling and case of your category name

3. **"Status 'Working' not found"**
   - The script will list available status labels
   - Verify the status name matches exactly

4. **Connection errors**
   - Verify your SNIPE-IT URL is correct
   - Check network connectivity
   - Ensure your SNIPE-IT instance is accessible

## Performance & API Rate Limiting

The script is optimized for performance and respects SNIPE-IT's API rate limits by:
- Using server-side filtering via API query parameters (`category_id` and `status_id`)
- Only fetching assets that match your criteria instead of all assets
- Using reasonable pagination sizes (500 assets per request)
- Making sequential requests rather than parallel ones
- Including proper error handling for rate limit responses

This approach is significantly faster and more efficient than fetching all assets and filtering client-side, especially for large SNIPE-IT installations.

## Security Notes

- Store API tokens securely in your `.env` file
- Never commit your `.env` file or API tokens to version control
- Add `.env` to your `.gitignore` file
- Rotate API tokens regularly

## License

This script is provided as-is for educational and operational purposes.
