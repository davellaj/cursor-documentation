# Cursor Troubleshooting Guide

## 🚨 Common Issues & Solutions

### AI Features Not Working

#### Problem: AI Chat Not Responding

**Symptoms:**

- Chat panel opens but AI doesn't respond
- Error messages about API limits or connectivity

**Solutions:**

1. **Check Internet Connection**

   - Ensure stable internet connection
   - Try refreshing the page

2. **Verify API Key**

   - Check if your API key is valid
   - Ensure you haven't exceeded usage limits
   - Re-enter your API key if needed

3. **Restart Cursor**

   - Close and reopen Cursor
   - Check for updates

4. **Clear Cache**
   - Go to `Cmd+Shift+P` → "Developer: Reload Window"
   - Or restart Cursor completely

#### Problem: AI Edit Not Working

**Symptoms:**

- Edit button doesn't appear
- AI edit fails to generate code

**Solutions:**

1. **Check Selection**

   - Ensure code is properly selected
   - Try selecting different amounts of code

2. **Verify File Type**

   - AI edit works best with supported languages
   - Check if file extension is recognized

3. **Restart AI Session**
   - Close and reopen the edit panel
   - Try using chat instead

### Performance Issues

#### Problem: Cursor Running Slowly

**Symptoms:**

- Lag when typing
- Slow file operations
- High CPU/memory usage

**Solutions:**

1. **Disable Unnecessary Extensions**

   - Go to Extensions panel (`Cmd+Shift+X`)
   - Disable extensions you don't need
   - Restart Cursor

2. **Clear Workspace Cache**

   - Close Cursor
   - Delete `.cursor` folder in project (if exists)
   - Reopen project

3. **Check System Resources**

   - Monitor CPU and memory usage
   - Close other resource-intensive applications
   - Restart your computer if needed

4. **Optimize Settings**
   - Disable auto-save if not needed
   - Reduce file watching scope
   - Limit search indexing

#### Problem: Large Files Causing Issues

**Symptoms:**

- Cursor freezes with large files
- Slow scrolling and editing

**Solutions:**

1. **Split Large Files**

   - Break large files into smaller modules
   - Use imports/exports to maintain functionality

2. **Disable Features for Large Files**

   - Turn off syntax highlighting temporarily
   - Disable IntelliSense for very large files

3. **Use External Tools**
   - Use command-line tools for large file operations
   - Consider using specialized text editors for massive files

### Extension Problems

#### Problem: Extensions Not Working

**Symptoms:**

- Extension features unavailable
- Error messages about extensions

**Solutions:**

1. **Check Extension Status**

   - Go to Extensions panel
   - Look for error indicators
   - Try disabling and re-enabling

2. **Update Extensions**

   - Check for extension updates
   - Update Cursor to latest version
   - Restart after updates

3. **Extension Conflicts**
   - Disable all extensions
   - Re-enable one by one to find conflicts
   - Check extension compatibility

#### Problem: Language Support Missing

**Symptoms:**

- No syntax highlighting
- No IntelliSense for specific languages

**Solutions:**

1. **Install Language Extensions**

   - Search for language-specific extensions
   - Install official language support
   - Configure language settings

2. **Check File Associations**

   - Verify file extensions are correct
   - Set proper language mode (`Cmd+Shift+P` → "Change Language Mode")

3. **Configure Language Settings**
   - Check `settings.json` for language-specific configs
   - Ensure proper file associations

### Git Integration Issues

#### Problem: Git Panel Not Working

**Symptoms:**

- Source Control panel empty
- Git commands not available

**Solutions:**

1. **Check Git Installation**

   - Verify Git is installed: `git --version`
   - Ensure Git is in your PATH

2. **Verify Repository**

   - Check if folder is a Git repository
   - Run `git status` in terminal
   - Initialize Git if needed: `git init`

3. **Check Git Credentials**
   - Verify Git credentials are configured
   - Check SSH keys if using SSH

#### Problem: Git Conflicts Not Resolving

**Symptoms:**

- Merge conflicts remain after resolution
- Git status showing unresolved files

**Solutions:**

1. **Manual Conflict Resolution**

   - Open conflicted files
   - Look for conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
   - Edit files to resolve conflicts
   - Save and stage resolved files

2. **Use Git Commands**
   - `git add .` to stage resolved files
   - `git commit` to complete merge
   - `git status` to verify resolution

### Terminal Issues

#### Problem: Terminal Not Opening

**Symptoms:**

- Terminal panel doesn't appear
- Error messages about terminal

**Solutions:**

1. **Check Terminal Settings**

   - Go to Settings → Terminal
   - Verify shell path is correct
   - Check terminal.integrated.shell settings

2. **Reset Terminal**

   - `Cmd+Shift+P` → "Terminal: Kill All Terminals"
   - Try opening new terminal
   - Restart Cursor if needed

3. **Check Shell Configuration**
   - Verify shell exists and is accessible
   - Check shell configuration files (`.zshrc`, `.bashrc`)

#### Problem: Terminal Commands Not Working

**Symptoms:**

- Commands return errors
- PATH issues in terminal

**Solutions:**

1. **Check PATH Variable**

   - `echo $PATH` to see current PATH
   - Verify important directories are included

2. **Shell Configuration**
   - Check shell configuration files
   - Restart terminal to reload config
   - Use absolute paths temporarily

### File System Issues

#### Problem: Files Not Saving

**Symptoms:**

- Save operations fail
- "File is read-only" errors

**Solutions:**

1. **Check File Permissions**

   - Verify file permissions
   - Check if file is locked by another process
   - Use `chmod` to fix permissions

2. **Check Disk Space**

   - Ensure sufficient disk space
   - Clear temporary files if needed

3. **File Lock Issues**
   - Close file in other applications
   - Check for file locks
   - Restart Cursor

#### Problem: File Watching Issues

**Symptoms:**

- Changes not detected automatically
- File system events not working

**Solutions:**

1. **Increase File Watcher Limits**

   - On Linux: Increase `fs.inotify.max_user_watches`
   - On macOS: Check for file system limitations

2. **Check File Watching Settings**

   - Verify `files.watcherExclude` settings
   - Check if files are being ignored

3. **Restart File Watching**
   - `Cmd+Shift+P` → "Developer: Reload Window"
   - Restart Cursor

### AI Model Issues

#### Problem: Wrong AI Model Selected

**Symptoms:**

- AI responses don't match expected behavior
- Model-specific features unavailable

**Solutions:**

1. **Check Model Settings**

   - Go to Settings → AI
   - Verify correct model is selected
   - Check model availability

2. **Switch Models**
   - Try different available models
   - Check model-specific features
   - Restart AI session after switching

#### Problem: AI Context Issues

**Symptoms:**

- AI doesn't understand project context
- Responses seem generic

**Solutions:**

1. **Check Context Length**

   - Ensure relevant files are open
   - Use `.cursorrules` for project context
   - Provide specific context in prompts

2. **Improve Prompts**
   - Be more specific about requirements
   - Include relevant code snippets
   - Mention project constraints

### Workspace Issues

#### Problem: Workspace Settings Not Working

**Symptoms:**

- Project-specific settings ignored
- Extensions not loading for workspace

**Solutions:**

1. **Check Workspace Files**

   - Verify `.vscode/settings.json` exists
   - Check workspace configuration
   - Ensure proper JSON syntax

2. **Workspace Trust**

   - Check if workspace is trusted
   - Go to Settings → Security → Workspace Trust
   - Trust the workspace if needed

3. **Reload Workspace**
   - `Cmd+Shift+P` → "Developer: Reload Window"
   - Close and reopen workspace

## 🔧 Advanced Troubleshooting

### Debug Mode

Enable debug mode for more detailed error information:

1. `Cmd+Shift+P` → "Developer: Toggle Developer Tools"
2. Check Console tab for errors
3. Look for detailed error messages

### Reset Cursor

If all else fails, reset Cursor to default settings:

1. Close Cursor completely
2. Delete Cursor configuration folder:
   - macOS: `~/Library/Application Support/Cursor`
   - Windows: `%APPDATA%\Cursor`
   - Linux: `~/.config/Cursor`
3. Restart Cursor

### Check Logs

Cursor logs can provide detailed error information:

1. `Cmd+Shift+P` → "Developer: Open Logs Folder"
2. Check recent log files for errors
3. Look for patterns in error messages

## 📞 Getting Help

### Official Resources

- **Cursor Documentation**: [cursor.sh/docs](https://cursor.sh/docs)
- **Discord Community**: Join Cursor's Discord server
- **GitHub Issues**: Report bugs on GitHub

### Community Support

- **Stack Overflow**: Search for Cursor-related questions
- **Reddit**: r/cursor_ai community
- **Twitter**: Follow @cursor_ai for updates

### Before Asking for Help

1. **Document the Problem**: Screenshots, error messages, steps to reproduce
2. **Check Recent Changes**: What changed before the problem started?
3. **Try Basic Solutions**: Restart, clear cache, check settings
4. **Search Existing Issues**: Check if problem is already documented

---

_Most issues can be resolved with basic troubleshooting steps. If problems persist, the Cursor community is always ready to help!_
