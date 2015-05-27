Here are some useful ubuntu commands.

## Related to disk space and disk usage

- Check disk usage with human readable size
  ```shell
  df -H
  ```

- View all available partitions
  ```shell
  lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT,LABEL
  ```

- List top 6 biggest files under a folder
  ```
  sudo du -hsx /* | sort -rh | head -6
  ```