Welcome to the color_logger wiki!
The use color_logger is very simple you just import color_logger then from that import, import create_logger and it will return you logger.
python```
#This is an example:
from color_logger.color_logger import create_logger
log=create_logger("my_logger", True, logging.DEBUG)
#Now use it like a normal logging.Logger instance
```