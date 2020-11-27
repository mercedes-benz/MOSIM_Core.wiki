MConstraint constraint = new MConstraint(123);
MGeometryConstraint testConstraint = new MGeometryConstraint(1234);

constraint.GeometryConstraint = testConstraint;

MInstruction reachInstruction = new MInstruction("UniqueID", "reach","reach");
reachInstruction.Properties = new Dictionary<string,string>();
reachInstruction.Properties.Add("GraspConstraint",1234);
reachInstruction.Properties.Add("TargetObject","TargetObjectID");
reachInstruction.Constraints.Add(constraint);