 ObjectDAO o = new ObjectDAO(this, GRepo.Mode.LOCAL);
        
        User u = new User();
        u.name = "ali";
        
        o.Save("user",u);
        
        o.Load("user",User.class);