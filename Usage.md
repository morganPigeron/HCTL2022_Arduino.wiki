# Usage
Use this simple class like this :
```C++
#include "Hctl2022.h"
Hctl2022 counter(8,9,10);
void setup()
{
  Serial.begin(9600);
}

void loop()
{
  Serial.println(counter.hctlRead());
}
```

