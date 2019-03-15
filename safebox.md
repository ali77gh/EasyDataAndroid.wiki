 String key = DeviceKeyGenerator.Generate(this);
        SafeBox safeBox = new SafeBox(this,key);
        
        safeBox.Save("password","myPassword");
        
        safeBox.Load("password");