Here are several ways to flush/clear issues and files from the tracker:

## Method 1: Shell Commands (Fastest)

```bash
# Navigate to your project directory first
cd /path/to/your/project

# Clear all issues
echo "[]" > data/issues.json

# Clear all file metadata
echo "[]" > data/files.json

# Remove all uploaded files
rm -rf uploads/*

# Recreate .htaccess protection for uploads
echo -e "Order Deny,Allow\nDeny from all" > uploads/.htaccess
```

## Method 2: One-liner Shell Command

```bash
echo "[]" > data/issues.json && echo "[]" > data/files.json && rm -rf uploads/* && echo -e "Order Deny,Allow\nDeny from all" > uploads/.htaccess
```

## Method 3: PHP Script (flush.php)

Create a script called `flush.php`:

```php
<?php
// Clear issues
file_put_contents('data/issues.json', json_encode([], JSON_PRETTY_PRINT));

// Clear files metadata
file_put_contents('data/files.json', json_encode([], JSON_PRETTY_PRINT));

// Remove uploaded files
$files = glob('uploads/*');
foreach($files as $file) {
    if(is_file($file) && basename($file) !== '.htaccess') {
        unlink($file);
    }
}

echo "All issues and files have been flushed!\n";
?>
```

Run with:
```bash
php flush.php
```

## Method 4: Manual File Editing

1. Open `data/issues.json` and replace content with: `[]`
2. Open `data/files.json` and replace content with: `[]`  
3. Delete all files in `uploads/` folder (except `.htaccess`)

## Method 5: Via Web Interface (Add to main script)

You could add an admin-only flush function to the main tracker by adding this code:

```php
// Add after other POST handlers
if ($_POST && isset($_POST['flush_all']) && is_logged_in() && $_SESSION['role'] === 'admin') {
    if (verify_csrf($_POST['csrf_token'])) {
        // Clear data
        file_put_contents(ISSUES_FILE, json_encode([], JSON_PRETTY_PRINT));
        file_put_contents(FILES_FILE, json_encode([], JSON_PRETTY_PRINT));
        
        // Remove files
        $files = glob(UPLOADS_DIR . '*');
        foreach($files as $file) {
            if(is_file($file) && basename($file) !== '.htaccess') {
                unlink($file);
            }
        }
        
        header('Location: ?flushed=1');
        exit;
    }
}
```

## What Gets Cleared:

- **Issues**: All tickets and their comments
- **Files**: All uploaded attachments and their metadata
- **Preserved**: User accounts, language settings, configuration

## Recommendation:

Use **Method 1** (shell commands) for quick clearing during development, or **Method 3** (PHP script) for a reusable solution.