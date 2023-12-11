Backend API Endpoint Guide:

**/user/signup**(POST): Creates a user object, body current requires 3 fields\
{\
username: String, required, unique\
password: String, required, encrypted\
email: String, require, unique\
}

**/user/login**(POST): Checks if the username matches the user object's password through encryption, returns\
{passed: Bool}\
Body query takes 2 fields, maybe in the future, should add email/username option.\
{\
username: String, required\
password: String, required\
}\

**/category**(POST): Creates a category for object _prompts_, where each prompt created should be assigned a category (or in the future 1 or more categories), body should take\
{\
name: String, required, unique\
description: String, required\
}\

**/prompt**(POST): Creates a prompt object, this should be where the majority is. Body takes fields:\
{\
createdBy: ObjectId\
category: ObjectId, required\
title: String, required\
description: String, required\
createdAt: Date                              <------- unless specified, it'll auto stores date in ms (to keep consistent, should unify a time format)\
}\

**/prompt/[category]**(GET): _Dynamic routing_ where it returns a list of all prompts with the specified category\

**/prompt/[user]**(GET): _Dynamic routing_ where it returns a list of all prompts created by the specified user.\




