    command(af(fif(and(not(my(car)),red(car)),conclusion(friend(car))))).
    command(af(not(my(car)))).
    command(af(red(car))).
    
    /* the formula is rewritten using |s */
    command(sr).
    command(sdb).
    
    /* friend(car) should be derived, but it is not */
    command(sr).
    command(sdb).