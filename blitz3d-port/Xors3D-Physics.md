# Xors3D commands: Physics

195 of 195 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xCreateBallJoint%(firstBody%, secondBody%, pivotX#, pivotY#, pivotZ#, isGlobal% = false)` | implemented |
| `xCreateD6Joint%(firstBody%, secondBody%, pivot1X#, pivot1Y#, pivot1Z#, pivot2X#, pivot2Y#, pivot2Z#, isGlobal1% = false, isGlobal2% = false)` | implemented |
| `xCreateD6SpringJoint%(firstBody%, secondBody%, pivot1X#, pivot1Y#, pivot1Z#, pivot2X#, pivot2Y#, pivot2Z#, isGlobal1% = false, isGlobal2% = false)` | implemented |
| `xCreateHingeJoint%(firstBody%, secondBody%, pivotX#, pivotY#, pivotZ#, axisX#, axisY#, axisZ#, isGlobal% = false)` | implemented |
| `xEntityAddBoxShape(entity%, mass#, width# = 0.0, height# = 0.0, depth# = 0.0)` | implemented |
| `xEntityAddCapsuleShape(entity%, mass#, radius# = 0.0, height# = 0.0)` | implemented |
| `xEntityAddCompoundShape(entity%, mass#)` | implemented |
| `xEntityAddConcaveShape(entity%, mass#)` | implemented |
| `xEntityAddConcaveShapeProxy(entity%, proxy%, mass#)` | implemented |
| `xEntityAddConeShape(entity%, mass#, radius# = 0.0, height# = 0.0)` | implemented |
| `xEntityAddConvexShape(entity%, mass#)` | implemented |
| `xEntityAddConvexShapeProxy(entity%, proxy%, mass#)` | implemented |
| `xEntityAddCylinderShape(entity%, mass#, width# = 0.0, height# = 0.0, depth# = 0.0)` | implemented |
| `xEntityAddDummyShape(entity%)` | implemented |
| `xEntityAddSphereShape(entity%, mass#, radius# = 0.0)` | implemented |
| `xEntityAddTerrainShape(entity%)` | implemented |
| `xEntityAddTriMeshShape(entity%)` | implemented |
| `xEntityAddTriMeshShapeProxy(entity%, proxy%)` | implemented |
| `xEntityAddWheel%(chassisEntity%, wheelEntity%)` | implemented |
| `xEntityApplyCentralForce(entity%, x#, y#, z#, isGlobal% = true)` | implemented |
| `xEntityApplyCentralImpulse(entity%, x#, y#, z#, isGlobal% = true)` | implemented |
| `xEntityApplyForce(entity%, x#, y#, z#, pointx#, pointy#, pointz#, isGlobal% = true, globalPoint% = true)` | implemented |
| `xEntityApplyImpulse(entity%, x#, y#, z#, pointx#, pointy#, pointz#, isGlobal% = true, globalPoint% = true)` | implemented |
| `xEntityApplyTorque(entity%, x#, y#, z#, isGlobal% = true)` | implemented |
| `xEntityApplyTorqueImpulse(entity%, x#, y#, z#, isGlobal% = true)` | implemented |
| `xEntityAttachBody(entity%, body%)` | implemented |
| `xEntityBodyLocalPosition(entity%, x#, y#, z#)` | implemented |
| `xEntityBodyLocalRotation(entity%, pitch#, yaw#, roll#)` | implemented |
| `xEntityBodyLocalScale(entity%, x#, y#, z#)` | implemented |
| `xEntityCompoundAddBox%(entity%, width#, height#, depth#)` | implemented |
| `xEntityCompoundAddCapsule%(entity%, radius#, height#)` | implemented |
| `xEntityCompoundAddCone%(entity%, radius#, height#)` | implemented |
| `xEntityCompoundAddCylinder%(entity%, radius#, height#)` | implemented |
| `xEntityCompoundAddSphere%(entity%, radius#)` | implemented |
| `xEntityCompoundChildGetPitch#(entity%, index%)` | implemented |
| `xEntityCompoundChildGetRoll#(entity%, index%)` | implemented |
| `xEntityCompoundChildGetX#(entity%, index%)` | implemented |
| `xEntityCompoundChildGetY#(entity%, index%)` | implemented |
| `xEntityCompoundChildGetYaw#(entity%, index%)` | implemented |
| `xEntityCompoundChildGetZ#(entity%, index%)` | implemented |
| `xEntityCompoundChildSetPosition(entity%, index%, x#, y#, z#)` | implemented |
| `xEntityCompoundChildSetRotation(entity%, index%, pitch#, yaw#, roll#)` | implemented |
| `xEntityCompoundCountChildren%(entity%)` | implemented |
| `xEntityCompoundRemoveChild(entity%, index%)` | implemented |
| `xEntityCountContacts%(entity%)` | implemented |
| `xEntityCountWheels%(chassisEntity%)` | implemented |
| `xEntityCreateVehicle(chassisEntity%)` | implemented |
| `xEntityDetachBody%(entity%)` | implemented |
| `xEntityDisableSimulation(entity%, state%)` | implemented |
| `xEntityDisableSleeping(entity%, state% = 1)` | implemented |
| `xEntityFreeVehicle(chassisEntity%)` | implemented |
| `xEntityGetAngularDamping#(entity%)` | implemented |
| `xEntityGetAngularFactorX#(entity%)` | implemented |
| `xEntityGetAngularFactorY#(entity%)` | implemented |
| `xEntityGetAngularFactorZ#(entity%)` | implemented |
| `xEntityGetAngularSleepingThreshold#(entity%)` | implemented |
| `xEntityGetAngularVelocityX#(entity%, isGlobal% = true)` | implemented |
| `xEntityGetAngularVelocityY#(entity%, isGlobal% = true)` | implemented |
| `xEntityGetAngularVelocityZ#(entity%, isGlobal% = true)` | implemented |
| `xEntityGetAnisotropicFrictionX#(entity%)` | implemented |
| `xEntityGetAnisotropicFrictionY#(entity%)` | implemented |
| `xEntityGetAnisotropicFrictionZ#(entity%)` | implemented |
| `xEntityGetCollisionGroup%(entity%)` | implemented |
| `xEntityGetContact%(entity%, index%)` | implemented |
| `xEntityGetContactDistance#(entity%, index%)` | implemented |
| `xEntityGetContactGroup%(entity%)` | implemented |
| `xEntityGetContactImpulse#(entity%, index%)` | implemented |
| `xEntityGetContactNX#(entity%, index%)` | implemented |
| `xEntityGetContactNY#(entity%, index%)` | implemented |
| `xEntityGetContactNZ#(entity%, index%)` | implemented |
| `xEntityGetContactX#(entity%, index%)` | implemented |
| `xEntityGetContactY#(entity%, index%)` | implemented |
| `xEntityGetContactZ#(entity%, index%)` | implemented |
| `xEntityGetFriction#(entity%)` | implemented |
| `xEntityGetGravityX#(entity%)` | implemented |
| `xEntityGetGravityY#(entity%)` | implemented |
| `xEntityGetGravityZ#(entity%)` | implemented |
| `xEntityGetLinearDamping#(entity%)` | implemented |
| `xEntityGetLinearFactorX#(entity%)` | implemented |
| `xEntityGetLinearFactorY#(entity%)` | implemented |
| `xEntityGetLinearFactorZ#(entity%)` | implemented |
| `xEntityGetLinearSleepingThreshold#(entity%)` | implemented |
| `xEntityGetLinearVelocityX#(entity%, isGlobal% = true)` | implemented |
| `xEntityGetLinearVelocityY#(entity%, isGlobal% = true)` | implemented |
| `xEntityGetLinearVelocityZ#(entity%, isGlobal% = true)` | implemented |
| `xEntityGetMass#(entity%)` | implemented |
| `xEntityGetRaycastGroup%(entity%)` | implemented |
| `xEntityGetRestitution#(entity%)` | implemented |
| `xEntityHasBody%(entity%)` | implemented |
| `xEntityIsKinematic%(entity%)` | implemented |
| `xEntityIsSleeping%(entity%)` | implemented |
| `xEntityMakeKinematic(entity%, state%)` | implemented |
| `xEntityReleaseForces(entity%)` | implemented |
| `xEntitySetAngularFactor(entity%, x#, y#, z#)` | implemented |
| `xEntitySetAngularVelocity(entity%, x#, y#, z#, isGlobal% = true)` | implemented |
| `xEntitySetAnisotropicFriction(entity%, fx#, fy#, fz#)` | implemented |
| `xEntitySetCollisionGroup(entity%, group%)` | implemented |
| `xEntitySetContactGroup(entity%, group%)` | implemented |
| `xEntitySetDamping(entity%, linear#, angular#)` | implemented |
| `xEntitySetFriction(entity%, friction#)` | implemented |
| `xEntitySetGravity(entity%, x#, y#, z#)` | implemented |
| `xEntitySetLinearFactor(entity%, x#, y#, z#)` | implemented |
| `xEntitySetLinearVelocity(entity%, x#, y#, z#, isGlobal% = true)` | implemented |
| `xEntitySetMass(entity%, mass#)` | implemented |
| `xEntitySetRaycastGroup(entity%, group%)` | implemented |
| `xEntitySetRestitution(entity%, restitution#)` | implemented |
| `xEntitySetSleepingThresholds(entity%, linearThreshold#, angularThreshold#)` | implemented |
| `xEntitySleep(entity%)` | implemented |
| `xEntityWakeUp(entity%)` | implemented |
| `xEntityWheelGetContactEntity%(chassisEntity%, index%)` | implemented |
| `xEntityWheelGetPitch#(chassisEntity%, index%)` | implemented |
| `xEntityWheelGetRoll#(chassisEntity%, index%)` | implemented |
| `xEntityWheelGetSuspensionLength#(chassisEntity%, index%)` | implemented |
| `xEntityWheelGetYaw#(chassisEntity%, index%)` | implemented |
| `xEntityWheelSetAxle(chassisEntity%, index%, x#, y#, z#)` | implemented |
| `xEntityWheelSetBrake(chassisEntity%, index%, brake#)` | implemented |
| `xEntityWheelSetConnectionPoint(chassisEntity%, index%, x#, y#, z#, isGlobal% = false)` | implemented |
| `xEntityWheelSetEngineForce(chassisEntity%, index%, force#)` | implemented |
| `xEntityWheelSetFriction(chassisEntity%, index%, friction#)` | implemented |
| `xEntityWheelSetMaxSuspensionForce(chassisEntity%, index%, force#)` | implemented |
| `xEntityWheelSetMaxSuspensionTravel(chassisEntity%, index%, travel#)` | implemented |
| `xEntityWheelSetRadius(chassisEntity%, index%, radius#)` | implemented |
| `xEntityWheelSetRay(chassisEntity%, index%, x#, y#, z#)` | implemented |
| `xEntityWheelSetRollInfluence(chassisEntity%, index%, roll#)` | implemented |
| `xEntityWheelSetRotation(chassisEntity%, index%, rotation#)` | implemented |
| `xEntityWheelSetSteering(chassisEntity%, index%, steering#)` | implemented |
| `xEntityWheelSetSuspensionCompression(chassisEntity%, index%, compression#)` | implemented |
| `xEntityWheelSetSuspensionDamping(chassisEntity%, index%, damping#)` | implemented |
| `xEntityWheelSetSuspensionLength(chassisEntity%, index%, length#)` | implemented |
| `xEntityWheelSetSuspensionStiffness(chassisEntity%, index%, stiffness#)` | implemented |
| `xFreeEntityBody(entity%)` | implemented |
| `xFreeJoint(joint%)` | implemented |
| `xJointBallGetPivotX#(joint%, isGlobal% = false)` | implemented |
| `xJointBallGetPivotY#(joint%, isGlobal% = false)` | implemented |
| `xJointBallGetPivotZ#(joint%, isGlobal% = false)` | implemented |
| `xJointBallSetPivot(joint%, x#, y#, z#, isGlobal% = false)` | implemented |
| `xJointD6GetAngle#(joint%, axis% = 0)` | implemented |
| `xJointD6GetAngularLowerX#(joint%)` | implemented |
| `xJointD6GetAngularLowerY#(joint%)` | implemented |
| `xJointD6GetAngularLowerZ#(joint%)` | implemented |
| `xJointD6GetAngularUpperX#(joint%)` | implemented |
| `xJointD6GetAngularUpperY#(joint%)` | implemented |
| `xJointD6GetAngularUpperZ#(joint%)` | implemented |
| `xJointD6GetLinearLowerX#(joint%)` | implemented |
| `xJointD6GetLinearLowerY#(joint%)` | implemented |
| `xJointD6GetLinearLowerZ#(joint%)` | implemented |
| `xJointD6GetLinearUpperX#(joint%)` | implemented |
| `xJointD6GetLinearUpperY#(joint%)` | implemented |
| `xJointD6GetLinearUpperZ#(joint%)` | implemented |
| `xJointD6GetPitchAngle#(joint%)` | implemented |
| `xJointD6GetRollAngle#(joint%)` | implemented |
| `xJointD6GetYawAngle#(joint%)` | implemented |
| `xJointD6SetAngularLimits(joint%, lowerX#, lowerY#, lowerZ#, upperX#, upperY#, upperZ#)` | implemented |
| `xJointD6SetLimits(joint%, axis%, lower#, upper#)` | implemented |
| `xJointD6SetLinearLimits(joint%, lowerX#, lowerY#, lowerZ#, upperX#, upperY#, upperZ#)` | implemented |
| `xJointD6SetLowerAngularLimits(joint%, lowerX#, lowerY#, lowerZ#)` | implemented |
| `xJointD6SetLowerLinearLimits(joint%, lowerX#, lowerY#, lowerZ#)` | implemented |
| `xJointD6SetUpperAngularLimits(joint%, upperX#, upperY#, upperZ#)` | implemented |
| `xJointD6SetUpperLinearLimits(joint%, upperX#, upperY#, upperZ#)` | implemented |
| `xJointD6SpringSetParam(joint%, index%, enabled%, damping# = 1.0, stiffness# = 1.0)` | implemented |
| `xJointDisableCollisions(joint%, state%)` | implemented |
| `xJointEnable(joint%, state%)` | implemented |
| `xJointEnableMotor(joint%, enabled%, targetVelocity#, maxForce#, index% = 0)` | implemented |
| `xJointGetEntityA%(joint%)` | implemented |
| `xJointGetEntityB%(joint%)` | implemented |
| `xJointGetImpulse#(joint%)` | implemented |
| `xJointHingeGetAngle#(joint%)` | implemented |
| `xJointHingeGetLowerLimit#(joint%)` | implemented |
| `xJointHingeGetUpperLimit#(joint%)` | implemented |
| `xJointHingeSetAxis(joint%, x#, y#, z#)` | implemented |
| `xJointHingeSetLimits(joint%, lowerLimit#, upperLimit#, softness# = 0.9, biasFactor# = 0.3, relaxationFactor# = 1.0)` | implemented |
| `xJointHingeSetMotorTarget(joint%, targetAngle#, deltaTime#)` | implemented |
| `xJointIsEnabled%(joint%)` | implemented |
| `xPhysicsCountHits%()` | implemented |
| `xPhysicsDebugRender(state%)` | implemented |
| `xPhysicsGetCollisionFilter%(group0%, group1%)` | implemented |
| `xPhysicsGetContactFilter%(group0%, group1%)` | implemented |
| `xPhysicsGetHitDistance#(index% = 0)` | implemented |
| `xPhysicsGetHitEntity%(index% = 0)` | implemented |
| `xPhysicsGetHitNormalX#(index% = 0)` | implemented |
| `xPhysicsGetHitNormalY#(index% = 0)` | implemented |
| `xPhysicsGetHitNormalZ#(index% = 0)` | implemented |
| `xPhysicsGetHitPointX#(index% = 0)` | implemented |
| `xPhysicsGetHitPointY#(index% = 0)` | implemented |
| `xPhysicsGetHitPointZ#(index% = 0)` | implemented |
| `xPhysicsGetRaycastFilter%(rayGroup%, bodyGroup%)` | implemented |
| `xPhysicsRayCast(fromX#, fromY#, fromZ#, toX#, toY#, toZ#, rcType% = 0, rayGroup% = 0)` | implemented |
| `xPhysicsSetCollisionFilter(group0%, group1%, state%)` | implemented |
| `xPhysicsSetContactFilter(group0%, group1%, state%)` | implemented |
| `xPhysicsSetRaycastFilter(rayGroup%, bodyGroup%, state%)` | implemented |
| `xWorldGetGravityX#(world% = 0)` | implemented |
| `xWorldGetGravityY#(world% = 0)` | implemented |
| `xWorldGetGravityZ#(world% = 0)` | implemented |
| `xWorldSetFrequency(frequency#, world% = 0)` | implemented |
| `xWorldSetGravity(x#, y#, z#, world% = 0)` | implemented |
