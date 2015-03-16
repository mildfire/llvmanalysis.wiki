C++ function pointer representation

//function declaration
bool action(std::string name);

typedef bool (*Action)(std::string);

std::vector<Action> actions;

actions.push_back(action);

std::map<std::string, Action> KeyActionMap;







