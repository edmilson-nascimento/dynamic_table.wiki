# Troubleshooting

## Common Issues

### 1. Authorization Errors
```
Solution: Ensure you have proper authorization for:
- Table access (S_TABU_NAM)
- Program execution (S_PROGRAM)
```

### 2. Memory Issues
When processing large tables:
- Reduce the number of selected rows
- Use appropriate WHERE conditions
- Consider data paging

### 3. Runtime Errors
- Check table existence
- Verify field compatibility
- Ensure proper system memory allocation