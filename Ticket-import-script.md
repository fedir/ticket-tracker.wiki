ticket-import.php = ticket import script that's compatible with the main issue tracker.

## **Key Features:**

### **Format Support:**
- **Subject only**: `Fix login bug` → Creates ticket with subject "Fix login bug" and empty description
- **Subject + Description**: `Fix login bug;Users cannot login with special characters` → Subject: "Fix login bug", Description: "Users cannot login with special characters"

### **User Interface:**
- Clean, intuitive textarea for bulk input
- Default category selection for all imported tickets
- Live preview showing how tickets will be created
- Clear format instructions with examples

### **Security & Compatibility:**
- Uses same authentication system as main app
- CSRF protection
- Input sanitization
- Requires user to be logged in
- Redirects to main app if not authenticated

### **Smart Features:**
- **Live Preview**: Shows exactly how tickets will look before import
- **Error Handling**: Reports line-by-line errors if any issues occur
- **Success Feedback**: Shows count of imported tickets
- **Empty Line Handling**: Automatically skips blank lines
- **Auto-numbering**: Continues from existing ticket IDs

### **Usage:**

1. **Access**: Navigate to `tickets-import.php` (must be logged in)
2. **Select Category**: Choose default category for all tickets
3. **Enter Data**: Paste ticket data in format:
   ```
   Fix login bug;Users cannot login with special characters in password
   Add dark mode;Implement dark theme for better user experience  
   Update documentation
   Improve performance;Database queries are too slow on large datasets
   ```
4. **Preview**: See live preview of how tickets will be created
5. **Import**: Click "Import Tickets" to add them to your tracker

### **Example Import:**
```
Login not working;Password field doesn't accept special characters
Add export feature;Users want to export their data to CSV
Fix mobile layout
Performance issues;App is slow when loading large datasets
```

This creates 4 tickets with proper subjects and descriptions, all assigned to the selected category and marked as "New" status.
